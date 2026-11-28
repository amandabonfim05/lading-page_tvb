# Torres & Vilas Boas Advocacia — Landing Page

> Landing page de captação de clientes para um escritório de advocacia em Salvador/BA, **em produção** e integrada a uma campanha de Google Ads.
>
> 🌐 **[torresvilasboas.adv.br](https://torresvilasboas.adv.br)**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat&logo=cloudflare&logoColor=white)
![Google Tag Manager](https://img.shields.io/badge/Google_Tag_Manager-246FDB?style=flat&logo=googletagmanager&logoColor=white)

<p align="center">
  <img src="docs/preview-desktop.png" alt="Página no desktop" width="72%"/>
  &nbsp;
  <img src="docs/preview-mobile.png" alt="Página no celular" width="22%"/>
</p>

## Sobre o projeto

Projeto feito de ponta a ponta para um cliente real: **design no Figma, desenvolvimento, publicação, domínio e rastreamento de conversões** para Google Ads.

O objetivo da página é um só: transformar quem clica no anúncio em uma conversa no WhatsApp com o advogado certo.

### Destaques técnicos

- **Zero dependências:** HTML, CSS e JavaScript puros, sem framework, sem CDN e sem Google Fonts. A página inteira tem cerca de 300 KB, com fontes e imagens incluídas.
- **Performance:** fontes `woff2` com subconjunto só dos pesos usados, imagens em WebP otimizadas, fontes pré-carregadas e CSS embutido na própria página (nenhuma requisição extra para estilos).
- **Rastreamento de conversão:** os botões passam por uma página `/obrigado` que dispara o evento `lead_whatsapp` no GTM (com origem e área jurídica) e só então abre o WhatsApp com a mensagem pronta. Assim cada lead é medido no Google Ads.
- **SEO local:** dados estruturados JSON-LD (`LegalService`), meta tags e títulos voltados às palavras-chave da campanha.
- **Acessibilidade:** atributos ARIA, contraste alto e respeito a `prefers-reduced-motion`.
- **Deploy contínuo:** publicado no Cloudflare Workers a partir do GitHub, com domínio `.adv.br` registrado no Registro.br.

## Estrutura

```
public/
├── index.html            # landing page
├── obrigado/index.html   # página de conversão (evento GTM + redirecionamento ao WhatsApp)
├── fonts/                # Playfair Display + DM Sans (woff2)
└── img/                  # fotos e logo em WebP
wrangler.jsonc            # configuração do Cloudflare Workers
docs/MANUTENCAO.md        # guia de manutenção, GTM e publicação
```

## Rodando localmente

```bash
cd public
python3 -m http.server 8000
# abra http://localhost:8000
```

---

## 🇺🇸 English

**Landing page for a law firm in Salvador, Brazil. It is live and connected to a Google Ads campaign.**

I did the whole project for a real client: Figma design, hand-written HTML/CSS/JS with no frameworks or external dependencies (~300 KB in total), Cloudflare Workers deployment, domain setup, and conversion tracking. Every WhatsApp button goes through a `/obrigado` page that fires a Google Tag Manager event before opening the chat, so each lead is attributed in Google Ads. The page also includes JSON-LD structured data for local SEO and accessibility features such as ARIA attributes and reduced-motion support.

---

Desenvolvido por **[Amanda Bonfim](https://github.com/amandabonfim05)**
