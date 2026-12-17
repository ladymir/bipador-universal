# bipador-universal
Bipador Universal para leitura e exportação de pacotes

## Importar endereços da rota

Carregue um arquivo XLSX ou CSV da rota antes de bipar. O app procura colunas de código (como `SPX TN` ou `Tracking Number`), endereço (`Destination`), cidade e CEP e associa os dados aos pacotes pelo código. Também aceita ZIPs que contenham arquivos XLSX ou CSV. Os arquivos são processados localmente no aparelho.

O leitor usa os formatos de código de barras disponíveis no navegador. Se a planilha não tiver o código, o app tenta reconhecer o endereço do destinatário com OCR em português executado no próprio aparelho, priorizando o bloco identificado como destinatário. Se a etiqueta indicar o remetente sem identificar o destinatário, não usa esse endereço. O OCR preenche os campos de endereço; confira os dados antes de exportar. Se um pacote ficar pendente, bipa a etiqueta novamente para tentar outra leitura sem apagar o pacote. No primeiro uso, precisa baixar a biblioteca e o modelo de idioma pela internet; as imagens não são enviadas. PDFs ainda não são importados.

## Executar localmente

O projeto é um PWA estático e não exige instalação de dependências:

```bash
python3 -m http.server 8080
```

Depois, acesse `http://localhost:8080`. O acesso por câmera pode exigir HTTPS ou localhost.

## Implantação no GitHub Pages

O workflow `.github/workflows/deploy-pages.yml` publica o projeto automaticamente ao receber alterações na branch `main`.

Na configuração do repositório em **Settings > Pages**, selecione **GitHub Actions** como origem. A implantação pode ser iniciada manualmente em **Actions > Deploy to GitHub Pages > Run workflow**.
