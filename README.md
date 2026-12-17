# bipador-universal
Bipador Universal para leitura e exportação de pacotes

## Leitura de pacotes

Bipe o código de barras e o app tenta ler o endereço do destinatário impresso na etiqueta com OCR em português, executado no próprio aparelho. Se um pacote ficar pendente, bipa a etiqueta novamente para tentar outra leitura sem apagar o pacote. O endereço reconhecido aparece nos campos para conferência antes de exportar.

No primeiro uso, o app precisa baixar a biblioteca e o modelo de idioma pela internet; as imagens não são enviadas. PDFs ainda não são importados.

## Executar localmente

O projeto é um PWA estático e não exige instalação de dependências:

```bash
python3 -m http.server 8080
```

Depois, acesse `http://localhost:8080`. O acesso por câmera pode exigir HTTPS ou localhost.

## Implantação no GitHub Pages

O workflow `.github/workflows/deploy-pages.yml` publica o projeto automaticamente ao receber alterações na branch `main`.

Na configuração do repositório em **Settings > Pages**, selecione **GitHub Actions** como origem. A implantação pode ser iniciada manualmente em **Actions > Deploy to GitHub Pages > Run workflow**.
