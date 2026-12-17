# bipador-universal
Bipador Universal para leitura e exportação de pacotes

## Executar localmente

O projeto é um PWA estático e não exige instalação de dependências:

```bash
python3 -m http.server 8080
```

Depois, acesse `http://localhost:8080`. O acesso por câmera pode exigir HTTPS ou localhost.

## Implantação no GitHub Pages

O workflow `.github/workflows/deploy-pages.yml` publica o projeto automaticamente ao receber alterações na branch `main`.

Na configuração do repositório em **Settings > Pages**, selecione **GitHub Actions** como origem. A implantação pode ser iniciada manualmente em **Actions > Deploy to GitHub Pages > Run workflow**.
