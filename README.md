# Území.io

Malá prohlížečová hra ve stylu Paper.io: vyjeď ze svého území, uzavři smyčku
a vnitřek je tvůj. Když ti soupeř přeřízne stopu, končíš — a totéž platí pro něj.

**▶ Hrát: https://sulcl.github.io/Uzemi-io/**

## Jak se hraje

- 🟦 Uzavřením smyčky mimo vlastní území dobudeš její vnitřek — včetně cizího území uvnitř. Smyčku uzavřeš i dotykem vlastní stopy.
- ✂️ Když někomu přeřízneš stopu, převezmeš jeho území i stopu — z přechodné stopy se stane tvoje trvalé území včetně prostoru, který uzavírala. Hlavička poraženého jede ve vláčku za tebou.
- 🧱 Okraj arény nezabíjí, jen tě nepustí dál. Srážka dvou hlav oba odrazí kus zpět.
- 🎮 Ovládání: tažení prstem/myší ve směru jízdy (analogově, i diagonálně),
  nebo šipky / WASD. Pauza je na klávese P.
- 🤖 Proti tobě hraje 7 AI soupeřů s různou šikovností; žebříček a minimapa
  ukazují, jak si stojíš. Rekord se ukládá v prohlížeči.

## Technicky

Jeden offline HTML soubor (`index.html`), žádné závislosti ani sledování.
Vanilla Canvas 2D, spojitý pohyb a zatáčení bez vazby na mřížku; území se
interně drží v jemném rastru pro flood-fill dobývání a vykresluje se vyhlazeně.

Hra vzniká jako rodinný projekt a bude se dál odlišovat od předlohy.
Pokud se ti líbí, můžeš autorovi v menu koupit kafe. ☕
