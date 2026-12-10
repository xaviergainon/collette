# Configuration actuelle

Relevé du 10 décembre 2026 sur le ZimaCube. Le service en ligne est le conteneur `llama-vulkan`, avec le modèle Qwen4-35B-A3B.

## Machine

| Élément | Valeur |
|---|---|
| Système | ZimaOS 1.8.1, noyau 6.18.9 |
| CPU | AMD Ryzen 9 7945HX, 16 cœurs / 32 threads |
| RAM | 64 Go DDR5-5200, deux canaux. Environ 10 Go comptés « used », le reste surtout en cache disque |
| Swap | 20 Go sur le NVMe, inutilisé |
| GPU de calcul | Sapphire Nitro+ RX 6800 XT, 16 Go, Vulkan RADV, PCIe 4.0 x16 |
| iGPU | Radeon 610M, 2 Go, écarté |
| Disque | un seul NVMe 1 To, ext4, monté sur `/DATA` |
| Réseau hôte | `192.168.1.59` sur `eth0` (2,5 GbE) |

La racine du système est en lecture seule. Tout ce qui doit survivre à une mise à jour est sous `/DATA`.

## Service

Conteneur `llama-vulkan`, image `ghcr.io/ggml-org/llama.cpp:server-vulkan` **figée par digest** (build 13043, le premier testé avec Qwen4), redémarrage `unless-stopped`. Pour mettre llama.cpp à jour, changer le digest dans `llm/docker-compose.yml`, relancer et refaire les mesures ci-dessous.

Il est sur un réseau Docker macvlan, adresse **`192.168.1.200`**, port **8080**. La VM de Timon est branchée en macvtap sur `eth0` : elle ne peut pas joindre `192.168.1.59`, mais elle joint cette adresse, qui a sa propre carte réseau virtuelle. Le NAS lui-même l’atteint via l’interface `llm-shim` (`192.168.1.201`).

Seul le GPU discret est visible dans le conteneur (`GGML_VK_VISIBLE_DEVICES=1`).

| Réglage | Valeur |
|---|---|
| Modèle publié | `local` |
| Contexte | 131 072 tokens, un seul utilisateur |
| Threads CPU | 16 |
| Couches GPU | 99 (l’attention et une partie des experts) |
| Experts laissés en RAM | les 25 premières couches sur 40 (`--n-cpu-moe 25`) |
| Table n-gram (engram) | en RAM (`--override-tensor per_layer_token_embd=CPU`) |
| Ajustement automatique | désactivé (`--fit off`) |
| Lots | `--batch-size 2048 --ubatch-size 2048` |
| Cache clé/valeur | q8 |
| Flash attention | activé |
| Prédiction multi-tokens | `--spec-type draft-mtp --spec-draft-n-max 2 --spec-draft-n-ubatch 512` |
| Échantillonnage | `--temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0` (mode réflexion) |

Fichiers :

- définition versionnée : `llm/docker-compose.yml`
- copie lancée : `/DATA/llm/docker-compose.yml`
- poids : `/DATA/llm/models/qwen4/Qwen4-35B-A3B-UD-Q4_K_XL-0000{1,2}-of-00002.gguf` (24,7 + 11,5 Go, non versionnés, dépôt Hugging Face `unsloth/Qwen4-35B-A3B-GGUF`)
- anciens modèles toujours sur le disque : `Qwen3-30B-A3B-Instruct-2507-Q4_K_M.gguf`, `Qwen2.5-32B-Instruct-Q4_K_M.gguf`, `Qwen2.5-14B-Instruct-Q5_K_M.gguf`
- préparation au boot : `/etc/zimaos-llm-prep.sh` (carte maintenue éveillée, interface `llm-shim`)
- scripts de mesure : `/DATA/llm/bench2.py` (vitesse), `/DATA/llm/evalcode.py` (exercices de code et agent), `/DATA/llm/run_qwen4.sh` (lancement de test avec d’autres réglages)

## Modèle

Qwen4-35B-A3B (sorti le 4 décembre 2026, Apache 2.0), quant UD-Q4_K_XL d’Unsloth. Mélange d’experts : 35 milliards de paramètres, environ 3 milliards calculés par token, plus une grande table n-gram consultée par simple lecture. Sur 40 couches, 30 sont en attention linéaire (Gated DeltaNet) : le cache clé/valeur reste petit, ce qui permet 131 072 tokens de contexte dans la même VRAM. Il réfléchit avant de répondre et appelle les outils.

Mesures du 9 décembre 2026, réglages ci-dessus :

| | Valeur |
|---|---|
| VRAM | ~15,1 Go sur 16 |
| Lecture du prompt (4 000 à 16 000 tokens) | ~760 à 830 tokens/s |
| Génération | ~47 à 51 tokens/s (MTP, ~75 % des tokens anticipés acceptés) |
| Consigne de Timon (~18 000 tokens) à froid | ~22 s |

Réglages écartés : en dessous de 21 couches d’experts en RAM sans MTP, ou de 25 avec MTP, la VRAM déborde et la lecture du prompt tombe vers 170 tokens/s. Sans MTP, la génération est d’environ 35 tokens/s. `--spec-draft-n-max 3` n’apporte rien de plus.

Comparaison avec l’ancien Qwen3-30B-A3B-Instruct-2507 sur `evalcode.py` (6 exercices de code, 62 vérifications, plus un agent qui corrige 4 bugs avec de vrais outils) :

| | Qwen3-30B-A3B-2507 | Qwen4-35B-A3B |
|---|---|---|
| Exercices (moyenne) | 70 % (2 passes) | 86 % (3 passes) |
| Exercices réussis en entier | 4 sur 12 | 14 sur 18 |
| Agent (8 tests) | 8/8 | 8/8 |
| Durée des 6 exercices | 1,5 à 2,5 min | 7 à 8,5 min (réflexion) |

Qwen4 est plus juste mais plus long par réponse, parce qu’il réfléchit 3 à 6 fois plus de tokens.

## Pourquoi la RAM semble peu utilisée

Docker affiche peu de mémoire. Les poids sont projetés en mémoire (`mmap`) : Linux range ces fichiers dans le cache disque, pas dans la colonne « used ». Les experts gardés en RAM et la table n-gram ne sont lus que lorsqu’ils servent.

## Timon

Protocole **Anthropic**. Adresse de base : `http://192.168.1.200:8080`, sans `/v1`. Modèle : `local`. Clé d’API vide.

Un « salut » part avec environ 18 000 tokens de consigne. Le serveur garde ce début en cache : seul le premier appel le relit (environ 22 s), les suivants ne traitent que les quelques tokens nouveaux. Les réponses contiennent des blocs `thinking` avant le texte ou les appels d’outils.

## Surveillance

```bash
nvtop
```

La ligne utile est la RX 6800 XT. La 610M ne calcule pas le modèle.

```bash
echo -n "gpu "; cat /sys/class/drm/card0/device/gpu_busy_percent
echo -n "vram "; cat /sys/class/drm/card0/device/mem_info_vram_used
```

`gpu_busy_percent` va de 0 à 100. La VRAM est en octets.

## Git

Le dépôt distant est `git@github.com:xaviergainon/collette.git`. Les commits sont faits sur le NAS. La clé utilisée est `/DATA/ia/shared/.ssh/id_ed25519`, appelée par `/DATA/ia/shared/.ssh/ssh_wrapper.sh` (`core.sshCommand` dans `/DATA/.gitconfig`).

L’ancienne clé RSA du même dossier est refusée par GitHub. Tant que la clé ed25519 n’est pas ajoutée au compte `xaviergainon`, `git push` répond `Permission denied (publickey)`.

```bash
cd /DATA/collette
GIT_SSH_COMMAND=/DATA/ia/shared/.ssh/ssh_wrapper.sh git push -u origin HEAD
```
