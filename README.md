# Collette

Configuration du modèle local utilisé par Timon sur le ZimaCube. Le topo complet est dans [docs/configuration.md](docs/configuration.md).

## Adresse

Depuis la VM (macvtap, qui ne joint pas l’IP du NAS) :

- API OpenAI et Anthropic : `http://192.168.1.200:8080`
- Pour Timon en protocole Anthropic, l’adresse de base est **sans** `/v1`
- Nom du modèle : `local`
- Clé d’API : vide

## Machine

- ZimaOS 1.8.1, ZimaCube
- Ryzen 9 7945HX, 64 Go de RAM
- Sapphire Nitro+ RX 6800 XT, 16 Go, Vulkan (RADV). L’iGPU 2 Go n’est pas utilisé
- Disque unique : NVMe 1 To monté sur `/DATA`

Le service est le conteneur `llama-vulkan` (`ghcr.io/ggml-org/llama.cpp:server-vulkan`). Les poids restent dans `/DATA/llm/models` et ne sont pas versionnés. Le fichier lancé est `llm/docker-compose.yml`, recopié vers `/DATA/llm/docker-compose.yml` au déploiement.

## Modèle

Qwen3-30B-A3B-Instruct-2507 en Q4_K_M. C’est un mélange d’experts : environ 30 milliards de paramètres au total, environ 3 milliards calculés par token.

`--n-cpu-moe 12` laisse les experts des 12 premières couches en RAM et met le reste, dont l’attention, sur la 6800 XT. La VRAM est alors autour de 15 Go sur 16. Le contexte est de 32 768 tokens, parce que Timon envoie environ 18 000 tokens de consigne même pour une question courte.

Mesure locale, après le premier appel : environ 60 tokens/s en génération et 160 tokens/s en lecture du prompt sur une question courte. Le premier appel après un redémarrage est plus lent, le temps de charger les experts.

Le 32B dense précédent saturait le CPU (environ 3 tokens/s) parce que chaque token lisait des couches entières qui ne tenaient pas en VRAM. Ici seuls les experts actifs sont lus.

## Git sur ZimaOS

La racine du système est en lecture seule. La clé SSH est sur `/DATA` :

- privée : `/DATA/ia/shared/.ssh/id_ed25519`
- wrapper : `/DATA/ia/shared/.ssh/ssh_wrapper.sh`
- `git config --global core.sshCommand` pointe vers ce wrapper

L’ancienne clé RSA (`id_rsa`, commentaire `xavie@DESKTOP-JI85VC2`) est refusée par GitHub. La clé ed25519 du 9 décembre 2026 doit être ajoutée au compte GitHub avant un `git push`.
