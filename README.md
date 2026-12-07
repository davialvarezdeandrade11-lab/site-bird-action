# ave-ação

**Educação ambiental contra o tráfico de aves silvestres em Salvador e Camaçari (Bahia).**
App web para celular, tablet e computador, em português, inglês e espanhol. Funciona como site, como app instalável (PWA) e como app nativo para Android e iPhone.

> Ave silvestre é da natureza, não de gaiola.

## O que o app tem

- **Aves:** 17 espécies visadas ou comuns na região, com desenho de plumagem, habitat, filtros (canoras, papagaios e araras, Mata Atlântica e restinga, ameaçadas) e busca.
- **Qual ave é essa?** Identificador simples por cor.
- **Ave do dia**, diário "Já vi esta ave", conquistas e progresso (salvos só no aparelho).
- **Onde observar:** parques e áreas de proteção de Salvador e Camaçari, com atalho para o mapa.
- **Quiz** com alternativas embaralhadas e **mitos e verdades**.
- **Casos e dados:** números e ocorrências recentes na Bahia, com link para a fonte.
- **Denuncie:** canais oficiais, contatos do Inema e gerador de texto de denúncia (copiar ou compartilhar).
- **Idiomas:** PT, EN e ES.
- **Acessibilidade:** tamanho do texto, alto contraste, tema claro/escuro/automático, leitura em voz alta e modo criança.
- **Funciona offline** como PWA ou APK (as fontes do Google dependem de internet; sem ela, usa a fonte do sistema).

## Estrutura

```
index.html          # o app inteiro, em um único arquivo (HTML + CSS + JS, sem dependências)
manifest.webmanifest, sw.js, icons/   # PWA (pasta web-pwa)
capacitor-android-ios/                # projeto Capacitor para Android e iOS
android-studio/                       # projeto Android Studio simples (WebView)
```

## Como rodar

Abra o `index.html` no navegador. Para testar o PWA, sirva a pasta com HTTPS ou `localhost`:

```bash
cd web-pwa
python3 -m http.server 8080   # abra http://localhost:8080
```

### Publicar o site

Envie a pasta `web-pwa` para Netlify, Cloudflare Pages, GitHub Pages ou Firebase Hosting. Ao atualizar o app, aumente o número da versão (`V`) em `sw.js`.

### Instalar

- **Android (Chrome):** menu ⋮ → Instalar app.
- **iPhone/iPad (Safari):** Compartilhar → Adicionar à Tela de Início.
- **Windows, Mac, Linux, Chromebook:** ícone de instalar na barra de endereços (Chrome ou Edge).

### App nativo (Android e iOS)

Requer Node.js. O iOS exige um Mac com Xcode.

```bash
cd capacitor-android-ios
npm install
npx cap add android
npx cap add ios
npx cap sync
npx cap open android   # ou: npx cap open ios
```

Para publicar nas lojas é preciso conta de desenvolvedor no Google Play e na Apple.

## Conteúdo e fontes

- Contatos e dados foram conferidos em fontes oficiais e na imprensa em **dezembro de 2026**. Números, telefones e regras mudam: confirme nos sites do **IBAMA** e do **Inema** antes de divulgar.
- Os telefones das prefeituras de Salvador e Camaçari **não foram confirmados**.
- Os desenhos das aves mostram cores aproximadas. Para fotos reais, o app aponta para a Wikipédia.
- Os resumos dos casos são do próprio app, com link para a matéria completa.
- Conteúdo educativo, sem valor de orientação jurídica.

## Privacidade

Não há servidor, cadastro nem rastreamento. Preferências, aves vistas e conquistas ficam no `localStorage` do aparelho. O texto da denúncia só sai do aparelho quando você compartilha.

## Contribuindo

Sugestões de espécies, correções de contatos e traduções são bem-vindas via *issues* e *pull requests*. Ao sugerir dados novos, inclua a fonte.

## Licença

Defina a licença do projeto (por exemplo, MIT para o código e CC BY 4.0 para os textos).

---

### English summary

**ave-ação** is a free, offline-capable web app (PT/EN/ES) that teaches how to recognize, avoid and report wild bird trafficking in Salvador and Camaçari, Bahia, Brazil. It ships as a single `index.html`, a PWA, and Capacitor/Android Studio projects. Contacts and data were checked in December 2026; please verify them before relying on them.

