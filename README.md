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
* **Mekanism** *(+ Generators & Tools)* — energia, processamento de minérios, Ósmio e equipamentos avançados.
* **Tom's Simple Storage**, **Functional Storage** & **Applied Energistics 2 (AE2)** — do armazenamento de baús conectados no início até rede digital no endgame.
* **Silent Gear** + **Silent's Gems** + **Immersive Ores** — novos minérios/gemas e ferramentas/armaduras modulares.

### Exploração, Vilas & Estruturas
* **Terralith** — biomas e geração de mundo reformulados.
* **ChoiceTheorem's Overhauled Village (`CTOV`)** + **Towns and Towers** — vilas únicas por bioma.
* **Coleção YUNG's completa** — Dungeons, Mineshafts, Strongholds, Fortalezas do Nether, Templos, Monumentos Oceânicos, Cabanas de Bruxa e Ilha do End refeitos.
* **Structory** *(+ Towers)* & **Explorify** — ruínas, torres e estruturas Vanilla+.
* **Waystones**, **Sophisticated Backpacks**, **Lootr**, **Artifacts**, **Farmer's Delight**, **Nature's Compass** & **Explorer's Compass**.

### Bosses, Combate & Dificuldade
* **L_Ender's Cataclysm** — dungeons gigantes e bosses de endgame.
* **Born in Chaos** — noites e cavernas mais perigosas com novos monstros e equipamentos (*Dark Metal*).
* **Apotheosis** — mini-bosses raros com loot especial, encantamentos avançados e *World Tiers*.
* **Mowzie's Mobs**, **Enhanced AI** & **Better Combat**.
  * *No Enhanced AI estão desligados: animais pacíficos atacando, creepers que se lançam no jogador e creepers que ficam rodeando o alvo.*

### Multiplayer, Qualidade de Vida & Visual
* **Simple Voice Chat** *(chat de voz por proximidade)* + **e4mc** *(abrir para LAN sem VPN)*
* **MikasRevs Phone**, **Corpse**, **InventoryHUD+**, **VeinMiner**, **FallingTree**, **Carry On**, **Emotecraft** & **What Are They Up To (Watut)**
* **Xaero's Minimap & World Map**, **EMI + JEI**, **Jade**, **AppleSkin**, **Just Zoom**, **Sound Physics Remastered** & **LambDynamicLights**
* **Performance:** `Sodium` + `Iris` + `Lithium` + `ModernFix` + `FerriteCore` + `ImmediatelyFast` + `EntityCulling`
* **Texturas & Shaders inclusos:** `Whimscape`, `Faithful 32x`, `Default Dark Mode` e `MakeUp - Ultra Fast`

---

## Dicas rápidas

* **Texturas recomendadas:** em *Opções → Pacotes de Recursos*, ative **Whimscape** *(ou **Faithful 32x**)* + **Default Dark Mode**.
* **Chat de voz no multiplayer:** o *Simple Voice Chat* já vem configurado no servidor; é só entrar e apertar `V` para abrir o menu.

---

## Servidor dedicado

O pack tem um servidor próprio rodando 24/7 (Debian + Docker, imagem `itzg/minecraft-server`, NeoForge `21.1.268`).

* **Acesso:** peça o endereço ao admin. O servidor usa **whitelist**, então seu nick precisa ser liberado antes.
* **Contas:** aceita contas originais e não-originais. Skins são restauradas pelo **SkinRestorer** (use `/skin` para trocar).
* **Chat de voz:** funciona direto pelo túnel, sem configurar nada no cliente.
* **Backups:** o mundo é salvo automaticamente todo dia às 03:00 (últimos 7 dias guardados).
* **Mods só do servidor:** `SkinRestorer` (não precisa instalar no cliente).
