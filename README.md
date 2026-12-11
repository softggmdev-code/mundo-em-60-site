# Mundo em 60 Studio

Site institucional estático do Mundo em 60 Studio. As quatro páginas são `index.html`, `termos.html`, `privacidade.html` e `contato.html`. Os recursos gráficos, a fonte e o CSS são servidos com o site. Não há dependências de instalação ou de compilação.

## Publicação

O GitHub Pages publica este site a partir da raiz do branch `main`, com HTTPS obrigatório. Os caminhos relativos funcionam no subdiretório do projeto.

| Página | URL oficial |
| --- | --- |
| Início | https://softggmdev-code.github.io/mundo-em-60-site/ |
| Termos de Serviço | https://softggmdev-code.github.io/mundo-em-60-site/termos.html |
| Política de Privacidade | https://softggmdev-code.github.io/mundo-em-60-site/privacidade.html |
| Contato | https://softggmdev-code.github.io/mundo-em-60-site/contato.html |

## Revisão do TikTok

- Use as URLs públicas acima no cadastro do app. A página inicial exibe links para os termos e a política sem abrir menu.
- Para verificar a propriedade das URLs no portal, use o prefixo HTTPS quando aplicável. Publique o arquivo de assinatura fornecido pelo TikTok no caminho que o portal indicar e confira se esse endereço está acessível.
- Na primeira revisão, grave o fluxo real no sandbox do TikTok. Mostre a autorização e as telas da integração com os escopos usados. Para um app web, o domínio no vídeo deve corresponder ao site informado. A documentação do TikTok restringe apps de uso privado ou pessoal.
- Solicite somente os escopos que têm uso demonstrável. O acesso a métricas dos vídeos usa `video.list`, e métricas do perfil como seguidores usam `user.info.stats`. Justifique `user.info.profile` apenas se o painel usar informações adicionais do perfil.
- Antes de disponibilizar a integração do TikTok, atualize a política com os dados efetivamente acessados, os prazos de conservação e o procedimento de exclusão e revogação.

Referências: [Diretrizes de revisão](https://developers.tiktok.com/docs/en/app-review-guidelines), [verificação das URLs](https://developers.tiktok.com/docs/en/getting-started-create-an-app#verify-url-ownership) e [escopos](https://developers.tiktok.com/docs/en/tiktok-api-scopes).

## Recursos visuais

A ilustração orbital é original e foi gerada para o site. A fonte Space Grotesk está sob a [SIL Open Font License](assets/space-grotesk-OFL.txt).