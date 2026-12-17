# AutoLab Overlays

Overlays leves, modernos e altamente personalizáveis em tempo real para **Automobilista 2 (AMS2)** e **rFactor 2 (rF2)** no Windows (x64).

> Esta é a edição dedicada exclusivamente aos **Overlays em tempo real** (leve, sem gravação de banco de dados ou telemetria pós-corrida).

![Visão Geral dos Overlays na Pista](images/04-overlays-em-pista.jpg)

---

## Tutorial Rápido (4 Passos)

### Passo 1 — Instalação (Windows x64)

Baixe na aba **[Releases](../../releases/latest)**:
- **`AutoLab-Overlays-Setup-v...-win-x64.exe`** *(Recomendado)* — Instalador completo que cria atalhos no Menu Iniciar e na Área de Trabalho (não exige instalação separada do .NET).
- **`AutoLab-Overlays-v...-win-x64.zip`** — Versão portátil: basta extrair e executar `AutoLabOverlays.exe`.

> **Aviso do Windows SmartScreen:** por ser um aplicativo independente sem assinatura digital paga (*Code Signing*), o Windows pode exibir *"O Windows protegeu o computador"* na primeira execução. Clique em **"Mais informações"** → **"Executar assim mesmo"**.

---

### Passo 2 — Configurar o Simulador

#### Automobilista 2 (AMS2)
1. Abra o jogo e acesse **Opções → Sistema**.
2. Em **Memória Compartilhada (Shared Memory)**, selecione **`Project CARS 2`**.
3. Em **Modo de Tela**, utilize **Janela sem Bordas (Borderless Windowed)** para que os overlays fiquem visíveis sobre o jogo.

![Configuração do AMS2](images/01-ams2-shared-memory.jpg)

#### rFactor 2 (rF2)
- Certifique-se de que o plugin **`rFactor2SharedMemoryMapPlugin64.dll`** esteja ativo no simulador.
- Utilize o jogo em **Borderless / Janela sem Bordas** e mantenha a opção **TopMost** ativada nos overlays.

---

### Passo 3 — Ativar e Personalizar no Hub

Ao abrir o **AutoLab Overlays**, você controla tudo pela tela principal:

![Hub AutoLab Overlays](images/02-hub-visao-geral.jpg)

1. **Ativar módulos**: ligue os switches na lista à esquerda (*Pilotagem*, *Radar & Pista* ou *Estratégia*).
2. **Modo Demo**: ative no topo direito para visualizar e ajustar todos os overlays com dados simulados sem precisar abrir o jogo.
3. **Controles rápidos (barra inferior)**:
   - **Escala** (`75%–200%`) e **Opacidade** (`30%–100%`).
   - **TopMost**: mantém o overlay sempre por cima do simulador.
   - **Click-through**: faz os cliques do mouse atravessarem o overlay durante a pilotagem.
   - **Mostrar quando**: escolha entre *Sempre*, *Só na pista*, *Ocultar nos boxes*, *Corrida / Qualy* ou *Treino / Hotlap*.
   - **FPS individual**: ajuste a taxa de quadros de cada overlay (`Global`, `10`, `15`, `30`, `60`, `120 FPS`).
4. **Esquema, Modelos e Tamanhos (`⚙ Configurar`)**:
   - Ajuste fino de **Largura** (`70%–160%`), **Altura** (`70%–160%`) e **Tamanho do texto** (`75%–150%`).
   - Escolha o **Modelo / Estilo** do overlay e ative/desative **Segmentos** individuais (ex.: ocultar histórico, coluna de pits, barra de duelo, etc.).

![Painel Configurar do Hub](images/03-hub-configurar.jpg)

---

### Passo 4 — Posicionar na Pista (`Ctrl + Alt + E`)

1. Entre na pista com o simulador aberto.
2. Pressione **`Ctrl + Alt + E`** para ativar o **Modo de Edição** (todos os overlays ativos ficam visíveis e destravados, mesmo os com regra *Só na pista*).
3. Arraste e redimensione pelas bordas (o **alinhamento magnético / Snap** ajuda a alinhar módulos; segure **`Alt`** para ajuste livre).
4. Pressione **`Esc`** (ou **`Ctrl + Alt + E`**) para travar novamente com `Click-through`.

---

## Atalhos Globais Padrão

| Atalho | Função |
| :--- | :--- |
| **`Ctrl + Alt + E`** | Ativa/desativa o **Modo de Edição** (`Esc` encerra e trava). |
| **`Ctrl + Alt + O`** | Abre o **Gerenciador Rápido** flutuante sobre o jogo. |
| **`Ctrl + Alt + H`** | Oculta ou exibe todos os overlays ativos (inclusive os com regra *Só na pista*). |

*(Todos os atalhos podem ser alterados ou desativados na aba **Ajustes** do Hub.)*

---

## Layouts Sugeridos

### Sprint Curto
- **Relativos (Carros Próximos)** posicionado na borda da tela.
- Um **Spotter / Radar** compacto ou **Ponto Cego (Blind Spot)** lateral.
- **Delta Bar** configurado com a regra **Corrida / Qualy** ou **Treino / Hotlap** (apenas na classificação).
- Todo o resto desativado para manter a visão da pista limpa.

### Corrida de Resistência (Endurance)
- **Relativos** com cores por classe ativadas.
- **Calculadora de Combustível** (ou **Combustível Rápido**).
- **Spotter / Radar** + **Ponto Cego** para controle de tráfego multiclasse.
- **Classificações (Standings)**, **Track Map 2D**, **Monitor de Clima & Pista** e **Tempos de Volta & Potencial** em uma segunda tela (ou cantos externos).

### Prática / Treino
- **Delta Bar** + **Input Telemetry** (rastreamento de pedais) para identificar exatamente onde você está perdendo tempo.
- Use o atalho **`Ctrl + Alt + H`** nas últimas voltas para ocultar rapidamente os overlays e validar o seu ritmo sem referências visuais.

---

## Catálogo Completo de Overlays (23 Módulos)

<details>
<summary><strong>Pilotagem & Telemetria (10 módulos)</strong></summary>

1. **DashBoard** — Painel completo com **8 modelos** (*Apex*, *Apex Low*, *Pod*, *Mini*, *Wing*, *Blade*, *Halo* e *Fan*), mostrador em degradê, ícones vetoriais (água, óleo, ABS, combustível) e segmentos configuráveis (*Tacômetro / RPM*, *Barra de Duelo*, *Barra de Info*, *Pedais & Gráfico*, *Posição & Delta*).
2. **Input Telemetry** — Gráfico ao vivo de acelerador, freio (destaque ABS), embreagem, linha de marcha e widget de marcha/RPM com Shift Light. **3 estilos**: *Completo*, *Compacto (Barras + Marcha)* e *Minimal (Somente Gráfico)*.
3. **Delta Bar & Tempo de Volta** — Barra proporcional em tempo real contra a melhor volta da sessão. **3 estilos**: *Barra Moderna*, *Compacto (Fino)* e *Estendido*.
4. **Velocímetro Analógico** — Mostrador de RPM, marcha, velocidade e alertas. **5 modelos**: *Clássico*, *Arco LED*, *Motorsport (Meio-Arco)*, *Minimalista (com indicadores internos)* e *Pro Motorsport (Degradê)*.
5. **Velocímetro Digital** — Leitura digital em destaque com barra de RPM. **3 modelos**: *Padrão*, *Barra LED Segmentada* e *Minimal (Marcha + Velocidade)*.
6. **MFD do Carro (Multi-Function)** — Painel compacto clicável com 4 abas: *Pneus & Freios*, *Suspensão & Solo*, *Motor & Combustível* e *Energia & Eletrônica*.
7. **Pneus & Suspensão** — Temperaturas IMO (Interna/Centro/Externa), desgaste, pressão, camber, freios e altura do chassi.
8. **Medidor de G (G-Force)** — Círculo de fricção em tempo real com força G lateral, longitudinal, rastro e pico máximo.
9. **Slip & Ponto de Frenagem** — Ângulo de slip ao vivo, contagem regressiva até a frenagem e marcha recomendada (*Padrão* e *Compacto*).
10. **Painel Composto (Overlay Builder)** — Painel personalizado montado pelo usuário com widgets modulares em layout horizontal ou vertical.

![Modelos do DashBoard](images/05-dashboard-modelos.jpg)
![Modelos do Velocímetro](images/06-velocimetro-modelos.jpg)

</details>

<details>
<summary><strong>Radar, Ponto Cego & Pista (6 módulos)</strong></summary>

11. **Relativos (Carros Próximos)** — Carros à frente e atrás na pista com posição, classe, composto, última volta e gap. **3 estilos**: *Completo*, *Compacto* e *Minimal*.
12. **Classificações (Standings)** — Tabela ao vivo da sessão com modo multiclasse (*Auto*, *Sempre multiclasse*, *Classe única*). **3 estilos**: *Completo*, *Compacto (Top 3 + ao redor)* e *Minimal*, com colunas configuráveis (*Pits*, *Classe*, *Composto*, *Voltas*).
13. **Track Map 2D** — Mapa do circuito ao vivo com posições numéricas e destaque do jogador. **3 estilos**: *Transparente (Traçado em Camadas)*, *Card Moderno (Degradê)* e *Setores S1 / S2 / S3*.
14. **Spotter / Radar** — Radar de proximidade com raio ajustável (`8 m` a `25 m`) e alertas laterais de perigo. **2 estilos**: *Radar Circular* e *Radar Retangular*.
15. **Ponto Cego (Blind Spot)** — Indicadores laterais `LEFT` / `RIGHT` com 10 cores configuráveis.
16. **Digiflag (Bandeiras LED)** — Painel matricial estilo FIA para bandeiras verde, amarela, azul, preta, branca, quadriculada e Safety Car.

![Estilos do Track Map 2D](images/07-trackmap-estilos.jpg)

</details>

<details>
<summary><strong>Estratégia, Clima & Sistema (7 módulos)</strong></summary>

17. **Calculadora de Combustível** — Consumo médio/máximo/mínimo, voltas restantes, janela de pit, barra do tanque e histórico por volta. **2 estilos**: *Completo (Com Histórico)* e *Estratégia (Sem Histórico)*.
18. **Combustível Rápido (Compacto)** — Resumo direto de combustível atual, consumo, meta e delta.
19. **Tempos de Volta & Potencial** — Melhor da sessão, volta potencial (melhores setores), recorde e histórico recente. **2 estilos**: *Completo* e *Compacto*.
20. **Monitor de Clima & Pista** — Temperatura do ar e do asfalto, condição da pista, intensidade de chuva e vento.
21. **Boost Box (DRS / ERS / Boost)** — Indicadores de Push-to-Pass/Boost, ERS, estado do DRS e última volta.
22. **Assistente de Pitbox** — Limitador de velocidade nos boxes (`Pit Limiter`) e alertas rápidos de parada.
23. **Performance (FPS / QPS)** — Monitor leve de taxa de quadros e leitura de telemetria.

</details>
