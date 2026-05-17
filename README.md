# Beleza Canina

Site estatico premium para a Beleza Canina Pet Shop e Consultorio Veterinario.

## Estrutura

- `index.html`: arquivo principal do site.
- `assets/images/`: imagens finais usadas pelo site.
- `assets/originals/`: imagens fonte enviadas pelo cliente, mantidas para futuras edicoes.
- `assets/legacy-images/`: imagens antigas em baixa resolucao, mantidas como backup.
- `vercel.json`: configuracao simples para deploy estatico na Vercel.

## Como atualizar conteudo

Edite o `index.html` quando precisar alterar textos, links, servicos, horarios, depoimentos, WhatsApp ou mapa.

Pontos mais comuns:

- WhatsApp: procure por `WHATSAPP_NUMBER`.
- Links sociais: procure por `instagram.com` e `facebook.com`.
- Servicos do formulario: procure por `<select id="servico"`.
- Mensagens por servico: procure por `serviceMessages`.
- Google Maps: procure por `google.com/maps`.
- Marcas: procure por `brand-track`.

## Como atualizar imagens

1. Coloque a nova imagem fonte em `assets/originals/`.
2. Copie a versao final otimizada para `assets/images/`.
3. Atualize o caminho no `index.html`.
4. Ajuste `width` e `height` no HTML para as dimensoes reais da nova imagem.

Imagens atualmente usadas:

- `assets/images/inicio-4k.png`
- `assets/images/logo-4k.png`
- `assets/images/servicos-4k.png`
- `assets/images/sobre-nos-4k.png`

## Validacao rapida

Como o site e estatico, basta abrir `index.html` no navegador. Para checar o JavaScript inline:

```powershell
$html = Get-Content -Raw -Path 'index.html'
$matches = [regex]::Matches($html, '<script>([\s\S]*?)</script>')
$script = $matches[$matches.Count - 1].Groups[1].Value
Set-Content -LiteralPath inline-check.js -Value $script -Encoding UTF8
node --check inline-check.js
Remove-Item -LiteralPath inline-check.js
```
