<p align="center"><a href="https://reinoup.com/"><img src="assets/reinoup-logo.webp" width="225" alt="ReinoUp"></a></p>

**[reinoup.com](https://reinoup.com/)** · English · [Português do Brasil](README.pt-BR.md)

# ReinoUp | Watch. Play. Learn. Grow in faith.

[![Watch the official ReinoUp trailer in Brazilian Portuguese](assets/trailer.jpg)](https://reinoup.com/trailer)

**[Watch the trailer](https://reinoup.com/trailer) · [Try The Creation for free](https://reinoup.com/app/jornada) · [Get ReinoUp for Android](https://reinoup.en.uptodown.com/android)**

ReinoUp brings Bible stories to families through narrated films, short lessons and games. The app and its voices are in **Brazilian Portuguese**. Start with *A Criação* (The Creation) for free. A family subscription unlocks the remaining stories.

## One story, three ways to explore

Imagine watching the first day of Creation together. When the light appears, pause and ask, **“What changed?”** Let your child tell the story back to you. Then choose where to go next.

- **Follow the Journey.** Open *Jornada* and tap *Começar*. The little lamb, Cordeirinho, introduces the story and responds as children answer. Missed a question? Revisit it in a short review. Finish the activities and open the reward chest.
- **Watch together.** Open [The Creation](https://reinoup.com/app/historia/gn-01-criacao) to return to the film or explore the story in chapters.
- **Play at your own pace.** Find pairs in a memory game, piece together an illustration or hunt for words from the story.

<table>
<tr><td align="center" width="50%"><img src="assets/cordeirinho.webp" width="155" alt="Cordeirinho, the little lamb who guides the Journey"><br><strong>A voice along the way</strong><br>Nandinha Aventureira voices the lamb. Kenneth narrates the stories.</td>
<td align="center" width="50%"><img src="assets/bau-recompensas.webp" width="180" alt="ReinoUp reward chest"><br><strong>A moment to celebrate</strong><br>Open the chest together and see the talents earned.</td></tr>
</table>

## Bring ReinoUp home

Use [the web app](https://reinoup.com/) in a browser, add it to your home screen as a PWA on supported devices, or [download the Android app on Uptodown](https://reinoup.en.uptodown.com/android). For a quick look before you start, browse [trailers and shorts](https://reinoup.com/videos).

## Behind the experience

We built the guided Journey alongside the film and game library. That gives a family a choice between a structured lesson and a favorite story they want to replay.

One small design decision came from watching how people play word search. Some want to drag across the letters. Others prefer tapping the first and last letter. Both gestures work, and voice prompts guide the player.

<details>
<summary>See the word search and read the design notes</summary>

<img src="assets/caca-palavras.png" width="300" alt="Completed Portuguese word search with narration controls">

[Read the product change log in Portuguese](docs/evolucao.md)
</details>

**Engineering.** React and TypeScript power the interface. Capacitor packages the Android app. A Rust API runs on Cloudflare Workers, with Supabase for accounts and data. Cloudflare Stream, Images and R2 deliver media. We produce voices with ElevenLabs and use Bun, Vite, Claude Code and OpenAI Codex in development.

**Built by Leandro Lemos and Ramon Ferreira at [AgroNet Labs](https://github.com/agronetlabs).** [Share feedback](https://github.com/agronetlabs/reinoup.com/issues/new/choose) or read the [participation guide](CONTRIBUTING.md). Reports are public. Please leave out children’s details, account information and identifiable screenshots.

This repository is a public product showcase. The application source remains private. No license to reuse the app, brand or content is granted.
