<p align="center"><a href="https://reinoup.com/"><img src="assets/reinoup-logo.webp" width="225" alt="ReinoUp"></a></p>

**[reinoup.com](https://reinoup.com/)** · [English](README.md) · Português do Brasil

# ReinoUp | Assista. Brinque. Aprenda. Cresça na fé.

[![Assista ao trailer oficial do ReinoUp](assets/trailer.jpg)](https://reinoup.com/trailer)

**[Assistir ao trailer](https://reinoup.com/trailer) · [Começar A Criação grátis](https://reinoup.com/app/jornada) · [Baixar para Android](https://reinoup.br.uptodown.com/android)**

O ReinoUp reúne filmes narrados, lições curtas e jogos para explorar a Bíblia em família. As histórias e as orientações são em **português do Brasil**. A primeira história, *A Criação*, é gratuita. A assinatura familiar libera as demais.

## Uma história, três jeitos de descobrir

Experimente assistir ao primeiro dia da Criação em família. Quando a luz aparecer, pause o filme e pergunte **“O que mudou?”** Deixe a criança contar do jeito dela. Depois, escolham juntos como continuar.

- **Seguir a Jornada.** Abra *Jornada* e toque em *Começar*. O Cordeirinho apresenta a história e reage às respostas. Se alguma pergunta ficar difícil, ela volta na revisão. Ao concluir as atividades, é hora de abrir o baú.
- **Assistir em família.** Abra [A Criação](https://reinoup.com/app/historia/gn-01-criacao) para rever o filme ou explorar a história em capítulos.
- **Brincar no próprio ritmo.** Encontre pares no jogo da memória, monte uma cena no quebra-cabeça ou procure palavras da história no caça-palavras.

<table>
<tr><td align="center" width="50%"><img src="assets/cordeirinho.webp" width="155" alt="Cordeirinho, o guia da Jornada"><br><strong>Uma voz que acompanha</strong><br>A Nandinha Aventureira dá voz ao Cordeirinho. Kenneth narra as histórias.</td>
<td align="center" width="50%"><img src="assets/bau-recompensas.webp" width="180" alt="Baú de recompensas do ReinoUp"><br><strong>Uma conquista para celebrar</strong><br>Abram o baú juntos e confiram os talentos conquistados.</td></tr>
</table>

## Leve o ReinoUp para casa

Abra [reinoup.com](https://reinoup.com/) no navegador, adicione o aplicativo à tela inicial como PWA em dispositivos compatíveis ou [baixe a versão Android na Uptodown](https://reinoup.br.uptodown.com/android). Para conhecer o ReinoUp em poucos minutos, explore os [trailers e shorts](https://reinoup.com/videos).

## Por trás da experiência

Criamos a Jornada ao lado das áreas de Histórias e Jogos. Assim, a família pode seguir uma lição guiada ou ir direto à história favorita para assistir de novo.

No caça-palavras, uma sugestão mudou a forma de jogar. Quem gosta de arrastar o dedo pode deslizar pelas letras. Quem prefere dar dois toques pode selecionar a primeira e a última letra. Os dois gestos funcionam com orientação por voz.

<details>
<summary>Veja uma partida e conheça as decisões de design</summary>

<img src="assets/caca-palavras.png" width="300" alt="Caça-palavras concluído com controles de narração">

[Veja o histórico de melhorias e validações](docs/evolucao.md)
</details>

**Engenharia.** A interface usa React e TypeScript. O Capacitor empacota a versão Android. A API em Rust roda em Cloudflare Workers, com Supabase para contas e dados. Cloudflare Stream, Images e R2 entregam a mídia. Produzimos as vozes com ElevenLabs e usamos Bun, Vite, Claude Code e OpenAI Codex no desenvolvimento.

**Criado por Leandro Lemos e Ramon Ferreira na [AgroNet Labs](https://github.com/agronetlabs).** [Envie uma sugestão](https://github.com/agronetlabs/reinoup.com/issues/new/choose) ou consulte o [guia de participação](CONTRIBUTING.md). Os relatos são públicos. Preserve os dados das crianças e evite incluir informações de conta ou capturas que identifiquem alguém.

Este repositório apresenta o produto ao público. O código do aplicativo permanece privado. A publicação não concede licença de reutilização do aplicativo, da marca ou dos conteúdos.
