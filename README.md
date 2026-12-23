# busca3d

Busca de modelos 3D em vários repositórios de uma vez: você digita um termo e recebe os links de busca prontos para MakerWorld, Printables, Thingiverse, Cults3D, MyMiniFactory, Mafagrafos, Creality Cloud, Thangs, Yeggi, STLFinder e Google (com filtro `site:`).

- Página estática, um único `index.html`, sem dependências
- Busca também em inglês: tradução automática (API gratuita do MyMemory, com glossário de reserva) e links EN + PT para cada site
- Escolha de sites e tema claro/escuro salvos no navegador
- Busca direto pela URL: `?q=agamemnon+helmet` (dá pra cadastrar como mecanismo de pesquisa no navegador com `?q=%s`)

## Rodando local

Abra `site/index.html` no navegador, ou:

```bash
docker compose up -d
# http://127.0.0.1:8090
```

## Deploy na VPS

Arquitetura: nginx do host como proxy de entrada, container escutando só em `127.0.0.1:8090`.

1. DNS: registro A `busca3d` → IP da VPS
2. Na VPS:
   ```bash
   git clone <url-deste-repo> /opt/busca3d
   cd /opt/busca3d && docker compose up -d
   cp busca3d.mocraveirodev.com.conf /etc/nginx/conf.d/
   nginx -t && systemctl reload nginx
   certbot --nginx -d busca3d.mocraveirodev.com
   ```
3. Para atualizar: `cd /opt/busca3d && git pull` (não precisa reiniciar o container).

O volume usa `:Z` por causa do SELinux (AlmaLinux).
