<div align="center">

<img src="img/logo-intro.png" alt="Yukoo Comms" width="320">

### ♥ Site de comissões de arte digital ♥

Um site para uma artista divulgar portfólio, preços e termos de serviço,<br>
feito com **HTML, CSS e JavaScript puros**, sem frameworks.

<br>

[![Ver site](https://img.shields.io/badge/✦_Ver_o_site_ao_vivo-b3121f?style=for-the-badge&logoColor=white)](https://gabrielasilvaz.github.io/Yukoo-Site/)

![HTML5](https://img.shields.io/badge/HTML5-5a0710?style=flat-square&logo=html5&logoColor=ffd6dc)
![CSS3](https://img.shields.io/badge/CSS3-5a0710?style=flat-square&logo=css3&logoColor=ffd6dc)
![JavaScript](https://img.shields.io/badge/JavaScript-5a0710?style=flat-square&logo=javascript&logoColor=ffd6dc)
![Responsivo](https://img.shields.io/badge/Responsivo-5a0710?style=flat-square)
![Licença MIT](https://img.shields.io/badge/Licença-MIT-5a0710?style=flat-square)

</div>

<br>

<img src="img/topo.png" alt="" width="100%">

## ✦ Sobre o projeto

O **Yukoo Comms** é o site de uma artista que vende desenhos digitais por encomenda. Ele reúne tudo o que um cliente precisa antes de fazer um pedido: as redes sociais da artista, a galeria de artes, a tabela de preços, o passo a passo do pedido e os termos de serviço.

A identidade visual é **gótica e fofa ao mesmo tempo**: fundo vinho com estrelas, cortina de laços pretos no topo e detalhes em vermelho e rosa, combinando com a logo da artista.

## ✦ Páginas

| Página | O que tem |
| :-- | :-- |
| 🏠 **Início** | Tela de entrada animada, links para as redes sociais, lista do que a artista faz e não faz, e termos de serviço em tópicos que abrem e fecham |
| 🎨 **Art** | Galeria do portfólio com visualizador: toque numa arte para abrir em tamanho grande |
| 💌 **Comissão** | Aviso de comissões abertas/fechadas, cards de preço, adicionais e o passo a passo de como pedir |

## ✦ Destaques

- 🎀 **Tela de entrada** com a logo e barra de carregamento, que aparece só na primeira visita da sessão
- 🌙 **Cortina animada** que desce e balança no topo da página
- ✨ **Elementos que surgem ao rolar**, um depois do outro, usando `IntersectionObserver`
- 📜 **Termos de serviço** em `<details>` com abertura deslizante feita pela Web Animations API
- 🖼️ **Visualizador de imagens** que fecha com clique fora ou com a tecla `Esc`
- 📱 **Layout responsivo** pensado para celular
- ♿ **Acessibilidade**: respeita `prefers-reduced-motion` (desliga as animações), textos alternativos nas imagens e `aria-label` nos ícones

## ✦ Galeria

<div align="center">
<table>
  <tr>
    <td><img src="img/Foto1.jpeg" alt="Arte 1" width="200"></td>
    <td><img src="img/Foto2.jpeg" alt="Arte 2" width="200"></td>
    <td><img src="img/Foto3.jpeg" alt="Arte 3" width="200"></td>
    <td><img src="img/Foto4.jpeg" alt="Arte 4" width="200"></td>
  </tr>
</table>
<sub>As artes pertencem à artista e não podem ser copiadas, editadas, repostadas ou usadas sem autorização.</sub>
</div>

## ✦ Tecnologias

- **HTML5** semântico (`header`, `nav`, `main`, `section`, `figure`, `details`)
- **CSS3**: variáveis, gradientes, `@keyframes`, media queries e fundo estrelado feito só com `radial-gradient`
- **JavaScript** puro: `IntersectionObserver`, `sessionStorage`, Web Animations API
- **Google Fonts**: Cinzel Decorative, Uncial Antiqua, Great Vibes e Quicksand

## ✦ Estrutura

```
Yukoo-Site/
├── index.html       → Início (redes, faço/não faço, termos)
├── comissao.html    → Preços e como pedir
├── estilos.css      → Estilos do Início e da Comissão
├── art/
│   ├── art.html     → Galeria do portfólio
│   └── art.css      → Estilos da galeria
└── img/             → Logo, cortina, favicons e artes
```

## ✦ Como rodar

Não precisa instalar nada. Clone o repositório e abra o `index.html` no navegador:

```bash
git clone https://github.com/GabrielaSilvaz/Yukoo-Site.git
cd Yukoo-Site
```

<br>

<div align="center">

**Desenvolvido com ♥ por [Gabriela S.](https://github.com/GabrielaSilvaz)**

<sub>Código sob licença [MIT](LICENSE). As artes e a logo são da artista e não entram na licença.</sub>

</div>
