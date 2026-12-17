# AutoLab Overlays

Overlays leves e altamente personalizáveis em tempo real para **Automobilista 2 (AMS2)** e **rFactor 2 (rF2)** no Windows (x64).

> Esta é a edição dedicada exclusivamente aos **Overlays em tempo real** (sem gravação de sessões em banco ou análise pós-corrida).

---

## Principais Recursos

- **22 Overlays independentes** organizados por categoria (*Pilotagem*, *Radar & Pista* e *Estratégia, Clima & Sistema*).
- **Renderização leve em alta fluidez**: janelas transparentes com `UpdateLayeredWindow`, controle individual de FPS (`Global`, `10`, `15`, `30`, `60`, `120 FPS`) e atualização inteligente apenas quando há mudança nos dados.
- **Hub Central com Preview ao Vivo e Modo Demo**: visualize e configure cada overlay antes mesmo de abrir o simulador.
- **Personalização completa por módulo**:
  - **Escala geral** (`75%–200%`), **Largura** (`70%–160%`), **Altura** (`70%–160%`) e **Tamanho do texto** (`75%–150%`).
  - **Opacidade** (`30%–100%`), **TopMost** (sempre visível sobre o jogo) e **Click-through** (cliques atravessam o overlay durante a pilotagem).
  - **Modelos/Estilos selecionáveis** e **Segmentos ativáveis/desativáveis** (mostrando apenas os itens existentes no estilo escolhido).
  - **Regras de exibição ("Mostrar quando")**: *Sempre*, *Só na pista*, *Ocultar nos boxes*, *Corrida / Qualy* ou *Treino / Hotlap*.
  - **Temas globais**: paletas selecionáveis aplicadas instantaneamente a todos os overlays.
- **Overlay Builder (Painel Composto)**: monte seu próprio painel modular combinando widgets em layout horizontal ou vertical.
- **Alinhamento magnético (Snap)** e **Atalhos Globais** configuráveis para editar ou ocultar overlays sem sair da pista.

---

## Catálogo de Overlays

### Pilotagem & Telemetria
1. **DashBoard** — Painel completo de instrumentos com **8 modelos** (*Apex*, *Apex Low*, *Pod*, *Mini*, *Wing*, *Blade*, *Halo* e *Fan*), mostrador em degradê, ícones vetoriais (água, óleo, ABS, combustível) e segmentos configuráveis (*Tacômetro / RPM*, *Barra de Duelo*, *Barra de Info*, *Pedais & Gráfico*, *Posição & Delta*).
2. **Input Telemetry** — Gráfico ao vivo de acelerador, freio (com destaque de ABS), embreagem, linha de marcha e widget de marcha/RPM com Shift Light. **3 estilos**: *Completo*, *Compacto (Barras + Marcha)* e *Minimal (Somente Gráfico)*.
3. **Delta Bar & Tempo de Volta** — Barra proporcional em tempo real comparando sua volta atual contra a melhor volta da sessão. **3 estilos**: *Barra Moderna*, *Compacto (Fino)* e *Estendido (Com Referência)*.
4. **Velocímetro Analógico** — Mostrador de RPM, marcha, velocidade e alertas. **5 modelos**: *Clássico*, *Arco LED*, *Motorsport (Meio-Arco)*, *Minimalista (com indicadores internos)* e *Pro Motorsport (Degradê)*, com toggles de *Alertas (ABS/TC/ESC)* e *Temperaturas & Combustível*.
5. **Velocímetro Digital** — Leitura digital em destaque com barra de RPM. **3 modelos**: *Padrão*, *Barra LED Segmentada* e *Minimal (Marcha + Velocidade)*.
6. **MFD do Carro (Multi-Function)** — Painel compacto com 4 abas clicáveis: *Pneus & Freios*, *Suspensão & Solo*, *Motor & Combustível* e *Energia & Eletrônica*.
7. **Pneus & Suspensão** — Temperaturas IMO (Interna/Centro/Externa), desgaste, pressão, camber, temperatura dos freios e altura do chassi.
8. **Medidor de G (G-Force)** — Círculo de fricção em tempo real com força G lateral, longitudinal, rastro e pico máximo.
9. **Slip & Ponto de Frenagem** — Ângulo de slip ao vivo, contagem regressiva até o ponto de frenagem e marcha recomendada (*Padrão* e *Compacto*).
10. **Painel Composto (Overlay Builder)** — Painel personalizado montado pelo usuário a partir de blocos modulares.

### Radar, Ponto Cego & Pista
11. **Relativos (Carros Próximos)** — Carros à frente e atrás na pista com posição, classe, composto, última volta e gap. **3 estilos**: *Completo*, *Compacto* e *Minimal*.
12. **Classificações (Standings)** — Tabela ao vivo da sessão com modo multiclasse (*Auto*, *Sempre multiclasse*, *Classe única*). **3 estilos**: *Completo*, *Compacto (Top 3 + ao redor)* e *Minimal*, além de colunas configuráveis (*Pits*, *Classe*, *Composto*, *Voltas*).
13. **Track Map 2D** — Mapa do circuito ao vivo com posições numéricas e destaque do jogador. **3 estilos**: *Transparente (Traçado em Camadas)*, *Card Moderno (Degradê)* e *Setores S1 / S2 / S3*.
14. **Spotter / Radar** — Radar de proximidade com raio ajustável (`8 m` a `25 m`) e alertas laterais de perigo. **2 estilos**: *Radar Circular* e *Radar Retangular*.
15. **Ponto Cego (Blind Spot)** — Indicadores laterais `LEFT` / `RIGHT` com 10 cores configuráveis.
16. **Digiflag (Bandeiras LED)** — Painel matricial estilo FIA para bandeiras verde, amarela, azul, preta, branca, quadriculada e Safety Car.

### Estratégia, Clima & Sistema
17. **Calculadora de Combustível** — Consumo médio/máximo/mínimo, voltas restantes, janela de pit, barra do tanque e histórico por volta. **2 estilos**: *Completo (Com Histórico)* e *Estratégia (Sem Histórico)*.
18. **Combustível Rápido (Compacto)** — Resumo direto de combustível atual, consumo, meta e delta.
19. **Tempos de Volta & Potencial** — Melhor da sessão, volta potencial (melhores setores), recorde e histórico recente. **2 estilos**: *Completo* e *Compacto*.
20. **Monitor de Clima & Pista** — Temperatura do ar e do asfalto, condição da pista, intensidade de chuva e vento.
21. **Boost Box (DRS / ERS / Boost)** — Indicadores de Push-to-Pass/Boost, ERS, estado do DRS e última volta.
22. **Assistente de Pitbox** — Limitador de velocidade nos boxes (`Pit Limiter`) e alertas rápidos de parada.
23. **Performance (FPS / QPS)** — Monitor leve de taxa de quadros e leitura de telemetria.

---

## Instalação (Windows x64)

Baixe na aba **[Releases](../../releases/latest)**:
- **`AutoLab-Overlays-Setup-v...-win-x64.exe`** *(Recomendado)* — Instalador completo que cria atalhos no Menu Iniciar e na Área de Trabalho (não exige instalação separada do .NET).
- **`AutoLab-Overlays-v...-win-x64.zip`** — Versão portátil: basta extrair e executar `AutoLabOverlays.exe`.

> **Aviso do Windows SmartScreen:** por ser um aplicativo independente sem assinatura digital paga (Code Signing), o Windows pode exibir *"O Windows protegeu o computador"* na primeira execução. Basta clicar em **"Mais informações"** e depois em **"Executar assim mesmo"**.

---

## Configuração nos Simuladores

### Automobilista 2 (AMS2)
1. Abra o jogo e vá em **Opções → Sistema**.
2. Em **Memória Compartilhada (Shared Memory)**, selecione **`Project CARS 2`**.
3. Para que os overlays apareçam sobre o jogo, utilize o AMS2 em **Modo Janela sem Bordas (Borderless Windowed)**.

### rFactor 2 (rF2)
- Certifique-se de que o plugin padrão de Shared Memory (`rFactor2SharedMemoryMapPlugin64.dll`) esteja ativo no simulador e utilize o jogo em **Borderless / Janela sem Bordas** com **TopMost** ativado nos overlays.

---

## Atalhos Padrão

- **`Ctrl + Alt + E`** — Ativa/desativa o **Modo de Edição** (exibe e destrava todos os overlays ativos para arrastar, redimensionar e alinhar com Snap; pressione `Esc` para travar novamente).
- **`Ctrl + Alt + O`** — Abre o **Gerenciador Rápido** de overlays.
- **`Ctrl + Alt + H`** — Oculta/exibe todos os overlays ativos (mesmo os configurados com regras condicionais como *Só na pista*).

*(Todos os atalhos podem ser personalizados ou desativados na aba **Ajustes** do Hub.)*
