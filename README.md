# Priestella (Minecraft 1.21.1 — NeoForge)

> *Priestella, a Cidade das Comportas d'Água de Re:Zero: engenharia, mecanismos e aventura.*

Modpack focado em **tecnologia, exploração, novos minérios, desafios e multiplayer com amigos**, otimizado para rodar liso a 60 FPS (inclusive em iGPU).

* **Minecraft:** `1.21.1`
* **Mod Loader:** `NeoForge 21.1.268`
* **Formato:** `packwiz` (atualização automática pelo Prism Launcher)

---

## Como instalar e atualizar automaticamente (Prism Launcher)

1. Crie uma instância no **Prism Launcher** com **Minecraft `1.21.1`** e **NeoForge `21.1.268`**.
2. Em **Editar → Configurações → Java**, defina a **Memória máxima** para **`6144 MiB`** *(6 GB)*.
3. Baixe o **`packwiz-installer-bootstrap.jar`** em [packwiz-installer-bootstrap/releases](https://github.com/packwiz/packwiz-installer-bootstrap/releases) e coloque-o dentro da pasta **`minecraft/`** da instância *(botão direito na instância → Pasta → `minecraft/`)*.
4. Em **Editar → Configurações → Comandos Personalizados**, marque a caixa e cole no **Comando de pré-lançamento**:

```text
"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/hanrri/priestella/main/pack.toml
```

Pronto! Toda vez que você clicar em **Iniciar**, o Prism Launcher sincroniza os mods automaticamente com este repositório.

---

### Já tinha instalado com o nome antigo?

O repositório mudou de `hanrri-modpack` para `priestella`. O endereço antigo ainda redireciona, mas atualize o **Comando de pré-lançamento** da sua instância para o endereço novo acima. Se quiser, renomeie a instância no Prism para `Priestella`. Mundos e configurações não mudam.

---

## Principais Mods

### Tecnologia, Armazenamento & Minérios
* **Create** + **Create: Enchantment Industry** — automação mecânica, trens, farms e XP líquido.
* **Create Stuff 'N Additions** — jetpacks, exoesqueleto e gadgets movidos a Create. O *Curios Jetpack* vai num slot de costas próprio, sem ocupar o peitoral nem o lugar da mochila.
* **Flux Networks** — energia sem fio entre as máquinas.
* **Mekanism** *(+ Generators & Tools)* — energia, processamento de minérios, Ósmio e equipamentos avançados.
* **Tom's Simple Storage**, **Functional Storage** & **Applied Energistics 2 (AE2)** — do armazenamento de baús conectados no início até rede digital no endgame.
* **Silent Gear** + **Silent's Gems** + **Immersive Ores** — novos minérios/gemas e ferramentas/armaduras modulares.

### Exploração, Vilas & Estruturas
* **Terralith** — biomas e geração de mundo reformulados.
* **ChoiceTheorem's Overhauled Village (`CTOV`)** + **Towns and Towers** — vilas únicas por bioma.
* **Coleção YUNG's completa** — Dungeons, Mineshafts, Strongholds, Fortalezas do Nether, Templos, Monumentos Oceânicos, Cabanas de Bruxa e Ilha do End refeitos.
* **Structory** *(+ Towers)*, **Explorify** & **Dungeons and Taverns** — ruínas, torres, tavernas e masmorras Vanilla+.
* **Brazil and Things** — capivara, Saci, quero-quero, camisas de time, guaraná, miojo e o *Bar do Zé*.
* **Waystones**, **Sophisticated Backpacks**, **Lootr**, **Artifacts**, **Farmer's Delight**, **Nature's Compass** & **Explorer's Compass**.

### Bosses, Combate & Dificuldade
* **L_Ender's Cataclysm** — dungeons gigantes e bosses de endgame.
* **Born in Chaos** — noites e cavernas mais perigosas com novos monstros e equipamentos (*Dark Metal*).
* **Apotheosis** — mini-bosses raros com loot especial, encantamentos avançados e *World Tiers*.
* **Mowzie's Mobs**, **Enhanced AI** & **Better Combat**.
  * *No Enhanced AI estão desligados: animais pacíficos atacando, creepers que se lançam ou ficam rodeando, mobs quebrando blocos ou veículos.*

### Multiplayer, Qualidade de Vida & Visual
* **Simple Voice Chat** *(chat de voz por proximidade)* + **e4mc** *(abrir para LAN sem VPN)*
* **Bridging Mod** *(colocar blocos na frente/embaixo sem mirar no bloco, como no Bedrock)*, **RPG-HUD** *(vida, fome e XP em barras com números, estilo RPG)*, **Armor Hider** *(esconder cada peça da armadura)*, **Music Player** *(ouvir música no jogo)*, **MikasRevs Phone**, **Corpse**, **InventoryHUD+**, **VeinMiner**, **FallingTree**, **Carry On**, **Emotecraft** & **What Are They Up To (Watut)**
* **Xaero's Minimap & World Map**, **EMI + JEI**, **Jade**, **AppleSkin**, **Just Zoom**, **Sound Physics Remastered** & **LambDynamicLights**
* **Performance:** `Sodium` + `Iris` + `Lithium` + `ModernFix` + `FerriteCore` + `ImmediatelyFast` + `EntityCulling`
* **Texturas inclusas:**
  * *Estilo base (escolha um):* `Whimscape`, `Faithful 32x` ou `Bare Bones` (visual dos trailers)
  * *Visual:* `Fresh Animations` (mobs animados, com `EMF` + `ETF`), `Better Leaves` (folhas volumosas), `Fancy Crops` (plantações mais bonitas), `Fast Better Grass` (grama nas laterais dos blocos), `Enchant Icons` (ícones e cores nos encantamentos), `Simple Grass Flowers` e `Ashen Simple Glass`
  * *Menus escuros:* `Unique Dark` (recomendado: cobre AE2, baú de Sky Stone, Tom's Storage, Apotheosis, Curios) ou `Default Dark Mode` (quebra algumas telas de mods). Use **só um**.
  * *Conforto:* `Low On Fire` (fogo menor na tela)
* **Shaders inclusos:** `Complementary Reimagined` (bonito, pesado), `MakeUp - Ultra Fast` (médio), `Mellow` (leve, visual de pintura) e `Miniature` (levíssimo, cara de vanilla com sombras e reflexos)

---

## Dicas rápidas

* **Texturas recomendadas:** em *Opções → Pacotes de Recursos*, ative nesta ordem (de cima para baixo): **Low On Fire**, **Enchant Icons**, **Fresh Animations**, **Fancy Crops**, **Better Leaves**, **Fast Better Grass**, **Unique Dark** e, por último, o estilo base (**Whimscape**, **Faithful 32x** ou **Bare Bones**).
* **PC mais fraco (iGPU)?** Se o FPS cair, desligue primeiro o **Better Leaves** e depois o **Fresh Animations**. Use só **um** estilo base (Whimscape, Faithful 32x ou Bare Bones): o Faithful 32x gasta 4× mais memória de vídeo.
* **Shader em iGPU:** prefira o **Mellow** (perfil *Fast*, com *Dynamic Shadows* desligado, que já é o padrão) ou o **Miniature**. Sombras em tempo real são o que mais derruba o FPS em qualquer shader.
* **Esconder a armadura:** aperte **J** para abrir o **Armor Hider** e escolha, peça por peça (capacete, peitoral, calça, botas, mão secundária), se ela aparece, some ou fica transparente. **K** liga/desliga tudo de uma vez. Os outros jogadores também veem.
* **Música:** aperte **F8** para abrir o **Music Player**: crie uma playlist e adicione músicas buscando no YouTube/SoundCloud, colando um link ou carregando arquivos/pastas do seu PC. Só você escuta.
* **Dormir no servidor:** basta **1 jogador** dormir para passar a noite.
* **Chat de voz no multiplayer:** o *Simple Voice Chat* já vem configurado no servidor; é só entrar e apertar `V` para abrir o menu.

---

## Servidor dedicado

O pack tem um servidor próprio rodando 24/7 (Debian + Docker, imagem `itzg/minecraft-server`, NeoForge `21.1.268`).

* **Acesso:** peça o endereço ao admin. O servidor usa **whitelist**, então seu nick precisa ser liberado antes.
* **Contas:** aceita contas originais e não-originais. Skins são restauradas pelo **SkinRestorer** (use `/skin` para trocar).
* **Chat de voz:** funciona direto pelo túnel, sem configurar nada no cliente.
* **Backups:** o mundo é salvo automaticamente todo dia às 03:00 (últimos 7 dias guardados).
* **Mods só do servidor:** `SkinRestorer` (não precisa instalar no cliente).
