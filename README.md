# Janus

Sistema de captura remota (áudio, vídeo e foto) sob demanda, composto por
três subprojetos neste repositório:

- **[agent/](agent/)** — app Android (Kotlin). Instalado no dispositivo que
  será controlado; roda como serviço, faz polling de comandos no backend e
  executa a captura solicitada.
- **[api/](api/)** — backend (Hono + TypeScript) em Cloudflare Workers, com
  D1 (metadados) e R2 (arquivos). Ponte entre o `agent` e o `frontend`.
- **[web/](web/)** — painel web (React + Vite), publicado no Cloudflare
  Pages. Lista dispositivos, dispara comandos e permite revisar as
  gravações.

Veja o README de cada subprojeto para setup e deploy específicos.
