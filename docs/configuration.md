# Configuration actuelle

Relevé du 9 décembre 2026 sur le ZimaCube. Le service en ligne est le conteneur `llama-vulkan`.

## Machine

| Élément | Valeur |
|---|---|
| Système | ZimaOS 1.8.1, noyau 6.18.9 |
| CPU | AMD Ryzen 9 7945HX, 16 cœurs / 32 threads |
| RAM | 64 Go. Environ 10 Go comptés « used », le reste surtout en cache disque |
| Swap | 20 Go sur le NVMe, inutilisé |
| GPU de calcul | Sapphire Nitro+ RX 6800 XT, 16 Go, Vulkan RADV |
| iGPU | Radeon 610M, 2 Go, écarté |
| Disque | un seul NVMe 1 To, ext4, monté sur `/DATA` |
| Réseau hôte | `192.168.1.59` sur `eth0` (2,5 GbE) |

La racine du système est en lecture seule. Tout ce qui doit survivre à une mise à jour est sous `/DATA`.

## Service

Conteneur `llama-vulkan`, image `ghcr.io/ggml-org/llama.cpp:server-vulkan`, redémarrage `unless-stopped`.

Il est sur un réseau Docker macvlan, adresse **`192.168.1.200`**, port **8080**. La VM de Timon est branchée en macvtap sur `eth0` : elle ne peut pas joindre `192.168.1.59`, mais elle joint cette adresse, qui a sa propre carte réseau virtuelle. Le NAS lui-même l’atteint via l’interface `llm-shim` (`192.168.1.201`).

Seul le GPU discret est visible dans le conteneur (`GGML_VK_VISIBLE_DEVICES=1`).

| Réglage | Valeur |
|---|---|
| Modèle publié | `local` |
| Contexte | 32 768 tokens, un seul utilisateur |
| Threads CPU | 16 |
| Couches GPU | 99 (l’attention et la plupart des experts) |
| Experts laissés en RAM | les 12 premières couches (`--n-cpu-moe 12`) |
| Ajustement automatique | désactivé (`--fit off`) |
| Cache clé/valeur | q8 |
| Flash attention | activé |

Fichiers :

- définition versionnée : `llm/docker-compose.yml`
- copie lancée : `/DATA/llm/docker-compose.yml`
- poids : `/DATA/llm/models/Qwen3-30B-A3B-Instruct-2507-Q4_K_M.gguf` (18 Go, non versionné)
- préparation au boot : `/etc/zimaos-llm-prep.sh` (carte maintenue éveillée, interface `llm-shim`)

## Modèle

Qwen3-30B-A3B-Instruct-2507, quant Q4_K_M. Mélange d’experts : environ 30 milliards de paramètres stockés, environ 3 milliards calculés pour chaque token.

Le 32B dense précédent (`Qwen2.5-32B-Instruct-Q4_K_M.gguf`, toujours sur le disque) ne tenait pas dans les 16 Go. Chaque token traversait des couches entières en RAM, le CPU montait à environ 16 cœurs et la génération restait autour de 3 tokens/s. La carte était pleine et presque inactive.

Avec le mélange d’experts, la VRAM reste autour de **14,9 Go sur 16**. La génération d’une question courte, une fois les experts chargés, est d’environ **60 tokens/s**. La lecture du prompt est d’environ **160 tokens/s** sur une question courte. Le premier appel après un redémarrage est plus lent.

## Pourquoi la RAM semble peu utilisée

Docker affiche quelques centaines de Mo. Le processus a environ 280 Mo de RAM privée et 5 Go de fichier projeté en mémoire (`mmap`). Linux range ce fichier dans le cache disque, pas dans la colonne « used ». Les poids qui comptent pour le calcul sont dans la VRAM. Les 12 couches d’experts en RAM ne sont lues que lorsque leur expert est choisi.

## Timon

Protocole **Anthropic**. Adresse de base : `http://192.168.1.200:8080`, sans `/v1`. Modèle : `local`. Clé d’API vide.

Un « salut » part avec environ 18 000 tokens de consigne. C’est pour ça que le contexte est à 32 768 et non à 8 192. La réponse met du temps surtout le temps de lire cette consigne, pas à cause du mot tapé.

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
