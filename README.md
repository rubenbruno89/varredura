# Varredura

**Radar de chuva animado, satélite GOES-East, avisos do INMET e previsão do tempo em um único arquivo HTML.**

Varredura é um site de meteorologia para o navegador, inspirado no [RainViewer](https://www.rainviewer.com/). Ele reúne o radar de chuva das últimas duas horas, imagens do satélite GOES-East, avisos meteorológicos oficiais do INMET e a previsão para qualquer ponto do mapa. Não há servidor, etapa de build, banco de dados nem chave de API: tudo acontece no navegador de quem visita.

<!-- Dica: adicione aqui uma captura de tela do site, por exemplo: ![Varredura em funcionamento](docs/screenshot.png) -->

## Sumário

- [Funcionalidades](#funcionalidades)
- [Fontes de dados](#fontes-de-dados)
- [Como usar](#como-usar)
- [Limites de uso e privacidade](#limites-de-uso-e-privacidade)
- [Limitações e transparência](#limitações-e-transparência)
- [Como funciona](#como-funciona)
- [Personalização](#personalização)
- [Acessibilidade e compatibilidade](#acessibilidade-e-compatibilidade)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Estado e próximos passos](#estado-e-próximos-passos)
- [Aviso legal](#aviso-legal)
- [Créditos](#créditos)
- [Licença](#licença)

## Funcionalidades

**No mapa**

- **Radar de chuva animado**, com os quadros das últimas duas horas, linha do tempo, botão de reproduzir e legenda. Pausado, só o quadro escolhido é baixado; ao reproduzir, os demais são pré-carregados para a animação ficar fluida.
- **Satélite GOES-East**: até 8 imagens, de 20 em 20 minutos, com a mesma linha do tempo.
- **Leitura do radar no ponto escolhido**: intensidade em dBZ, taxa estimada em mm/h, distância e direção da chuva mais próxima, comparação com o quadro de cerca de 30 minutos antes e um aviso explícito quando o ponto não tem cobertura de radar.
- **Avisos do INMET** desenhados como polígonos sobre o mapa e detalhados no painel, filtrados para o ponto escolhido.
- **Camadas opcionais**: áreas sem cobertura de radar, avisos do INMET e temperatura estimada nas capitais (os valores são clicáveis).
- Mapa de fundo escuro com nomes de lugares em português quando o serviço de base oferece a tradução.

**No painel do lugar**

- Temperatura, condição do tempo, sensação térmica e horário local.
- Gráfico das próximas 24 horas com temperatura, chuva e probabilidade de precipitação; passe o cursor ou toque para ler cada hora.
- Próximos 7 dias: condição, mínima, máxima, probabilidade e faixa de temperatura.
- Vento com direção, rajadas, umidade, ponto de orvalho, pressão, visibilidade, índice UV e nascer/pôr do sol.
- Avisos do INMET válidos para o ponto, com nível, início, fim e riscos.

**Resiliência**

- Se o RainViewer falhar, o mapa avisa e o site tenta de novo a cada 2 minutos.
- Se o GIBS não listar os horários do satélite, o site usa horários estimados pelo relógio (últimas imagens disponíveis, com atraso de segurança).
- Se o INMET não responder, o painel mostra uma mensagem e o link oficial, sem derrubar o restante.
- Se o mapa de base não carregar, o radar continua sobre um fundo simples. Sem WebGL, o mapa avisa e a previsão continua funcionando.
- O lugar escolhido fica salvo no `localStorage`; nada é enviado a servidores do projeto.

## Fontes de dados

| Dado | Provedor | Como é usado | Ritmo no site |
| --- | --- | --- | --- |
| Radar de chuva | [RainViewer Weather Maps API](https://www.rainviewer.com/api/weather-maps-api.html) | Metadados em `api.rainviewer.com/public/weather-maps.json`; ladrilhos em `tilecache.rainviewer.com` | Metadados a cada 2 min; os quadros vêm da própria API (2 h de passado, de 10 em 10 min) |
| Satélite | [NASA GIBS](https://nasa-gibs.github.io/gibs-api-docs/access-basics/), camada `GOES-East_ABI_GeoColor` | WMTS REST em EPSG:3857; horários obtidos por `DescribeDomains` | A cada 10 min, apenas se a aba Satélite já tiver sido aberta |
| Previsão | [Open-Meteo](https://open-meteo.com/en/docs) | `api.open-meteo.com/v1/forecast` (atuais, 24 h horárias, 7 dias) | Ao trocar de lugar e a cada 15 min |
| Busca de cidades | Open-Meteo Geocoding | `geocoding-api.open-meteo.com/v1/search` | A cada digitação, com espera de 260 ms |
| Nome do ponto escolhido | OpenStreetMap / Nominatim | `nominatim.openstreetmap.org/reverse` | Ao clicar no mapa ou usar a localização, uma vez por ponto |
| Avisos meteorológicos | [INMET](https://avisos.inmet.gov.br/) | `apiprevmet3.inmet.gov.br/avisos/ativos` | A cada 10 min e ao trocar de lugar |
| Temperatura nas capitais | Open-Meteo | Uma única chamada com vários pontos | Junto com a previsão (15 min) |
| Mapa de fundo | [OpenFreeMap](https://openfreemap.org/) | Estilo `styles/dark` e tiles vetoriais | Uma vez, ao abrir a página |

Dependências de front-end: [MapLibre GL JS](https://maplibre.org/) 5.24.2, via jsDelivr, e a fonte Archivo, via Google Fonts. O restante — HTML, CSS e JavaScript — está embutido em `index.html`.

## Como usar

### Publicar no GitHub Pages

1. Envie `index.html` e `README.md` para um repositório no GitHub.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
3. Salve e aguarde alguns minutos. O site fica em `https://<usuario>.github.io/<repositorio>/`.

O GitHub Pages serve tudo por HTTPS, o que é necessário para o botão de localização funcionar.

### Rodar localmente

```bash
python3 -m http.server 8080
# depois abra http://localhost:8080
```

Qualquer servidor de arquivos estáticos serve. Não há instalação, compilação nem variáveis de ambiente.

### Controles

- **Arrastar e rolar** exploram o mapa; um **clique** define o ponto analisado. Com a camada de capitais ligada, os nomes das capitais também são clicáveis.
- **Radar / Satélite** alterna o tipo de imagem; **Camadas** liga e desliga as sobreposições.
- **Reproduzir** inicia a animação; o controle deslizante escolhe o quadro. Pausar interrompe o carregamento dos demais quadros.
- Na **busca**, as setas percorrem as sugestões, Enter escolhe e Esc fecha a lista.
- O botão de **mira** usa a localização do navegador. É preciso permitir o acesso. O resultado vira o lugar escolhido e fica salvo apenas no navegador do visitante, como qualquer outro lugar; nada é enviado ao autor do projeto.

## Limites de uso e privacidade

- **RainViewer.** A API pública gratuita é destinada a uso pessoal, educacional e comunitário de pequeno porte, sem garantia de disponibilidade. Uso comercial ou de alto volume precisa ser combinado com o RainViewer. Os limites e serviços mudaram em 2025–2026; vale consultar o [resumo da transição](https://www.rainviewer.com/api/transition-faq.html).
- **Limite de requisições.** O RainViewer aceita 100 requisições por IP a cada minuto. O site se limita a 92 por janela de 60,5 s, compartilhadas entre quadros, cobertura e leitura do ponto, e guarda até 360 ladrilhos em memória. Como as requisições saem do navegador de cada visitante, o limite é contado por IP do visitante, não do servidor do site.
- **Open-Meteo.** O plano gratuito tem limites e condições próprias; para uso comercial, confira os termos do provedor.
- **NASA GIBS.** As imagens devem ser creditadas ao NASA ESDIS, como já aparece no rodapé e na atribuição do mapa.
- **Nominatim.** É usado apenas para dar nome a um ponto clicado, nunca para autocompletar; o autocompletar usa a geocodificação do Open-Meteo.
- **Privacidade.** Não há cookies, anúncios, analytics ou backend. O único dado guardado é o último lugar escolhido, no `localStorage` do visitante. As coordenadas selecionadas aparecem nas requisições aos provedores (previsão, radar, satélite e, em cliques no mapa, geocodificação reversa); o IP do visitante é visível para esses provedores, como em qualquer site que carrega imagens externas.

## Limitações e transparência

**Radar**

- **Só o passado.** Desde 1º de janeiro de 2026, a API pública do RainViewer não oferece mais radar futuro (*nowcast*) nem satélite infravermelho. Este projeto usa o satélite da NASA e a previsão do Open-Meteo para cobrir essa lacuna. Não há previsão de chuva por extrapolação do radar.
- **Uma única paleta.** A API gratuita serve apenas o esquema *Universal Blue*, com zoom máximo 7. Os ladrilhos são pedidos com suavização e com a paleta de neve; acima do zoom 7 a imagem é ampliada.
- **Hora do quadro.** O horário exibido é o da geração do composto de radar, não necessariamente o da medição de cada radar que entrou nele.
- **Cobertura.** O radar não é global. A máscara de cobertura é consultada no ponto para distinguir "sem radar aqui" de "sem chuva aqui". Ainda assim, ausência de cor não é prova de tempo seco: ecos muito fracos, abaixo de cerca de 15 dBZ, aparecem quase transparentes e não entram na leitura.
- **Leitura no ponto.** A cor do pixel é convertida em dBZ pela tabela oficial do esquema Universal Blue, com interpolação aproximada entre linhas; pixels translúcidos (alpha < 250) e valores abaixo de 20 dBZ são tratados como ausência de chuva. A taxa em mm/h usa a relação de Marshall–Palmer (Z = 200 R^1,6), é uma estimativa e pode superestimar ou subestimar a chuva real. A suavização dos ladrilhos também borra as bordas dos ecos.
- **Raio da busca.** A "chuva mais próxima" é procurada apenas no ladrilho centrado no ponto, num raio de até 126 pixels de zoom 7 — algo em torno de 150 km no equador, menos em latitudes altas. Não é uma varredura de todo o entorno.

**Satélite**

- Apenas **GOES-East**, com cobertura das Américas e oceanos próximos. A camada GeoColor mostra cor natural de dia e combinação com infravermelho à noite, com luzes de cidades fixas.
- As imagens chegam com dezenas de minutos de atraso. Antes de escolher os horários, o site descarta os dois mais recentes listados pelo GIBS, que às vezes ainda não foram renderizados, e usa no máximo as últimas 5 horas de horários.
- Os quadros são montados de 20 em 20 minutos a partir da listagem oficial; se ela falhar, os horários são estimados pelo relógio com atraso de segurança.

**Previsão**

- São **estimativas de modelo**, não medições de estação meteorológica. Os campos aparecem como "estimativa" no painel.
- O fuso horário é o do ponto escolhido (`timezone=auto` do Open-Meteo), e os horários do radar e do satélite são exibidos nesse mesmo fuso. Antes de a previsão carregar, vale o fuso do navegador.
- São 7 dias de previsão e 24 horas no gráfico; não há previsão por hora além desse período, nem dados de marés, neve acumulada ou qualidade do ar.

**Avisos do INMET**

- O endereço usado é o backend do portal do INMET, **não documentado** e sem licença publicada; o formato pode mudar sem aviso. Se a requisição falhar (bloqueio por IP, CORS ou mudança de endereço), o painel avisa e aponta o site oficial.
- Só há avisos para o **Brasil**. A lista de ativos é a fonte: quando um aviso é cancelado, ele deixa de aparecer. Os horários são lidos como UTC−3 (horário de Brasília), mesmo quando o texto original os marca como "Z".
- O mapa desenha apenas os avisos já em vigor; o painel também lista os que começam em breve. A detecção no ponto depende do polígono enviado pelo INMET e do campo `poligono` estar em GeoJSON.

**Outros**

- **Não é fonte oficial.** Este site é um visualizador independente e não substitui os avisos e boletins do INMET, da Defesa Civil ou de qualquer autoridade. Em emergência, ligue **199**.
- Não há testes automatizados. A lógica foi revisada manualmente e as APIs foram conferidas por requisições diretas; o INMET é o serviço menos previsível entre eles.
- O mapa depende de WebGL e de CDNs externos. Bloqueadores de conteúdo podem impedir o carregamento de ladrilhos; o painel de previsão continua funcionando. Não há modo offline.

## Como funciona

1. **Mapa e quadros.** O mapa usa o MapLibre GL JS com o estilo vetorial escuro do OpenFreeMap, adaptado: camadas de pontos de interesse e afins são removidas, os rótulos de lugares ganham halo e, quando há tradução, o nome em português. Os quadros de radar e satélite entram como fontes raster abaixo de uma camada-âncora invisível; fronteiras, avisos, rótulos e temperaturas das capitais ficam por cima do radar.
2. **Carregamento do radar.** Os metadados do RainViewer são lidos a cada 2 minutos. Cada quadro vira um ladrilho `https://tilecache.rainviewer.com<path>/512/{z}/{x}/{y}/2/1_1.png`. Um protocolo próprio (`rv://`) busca os bytes com cache em memória e controle de taxa, para que o mesmo ladrilho possa ser exibido no mapa e lido por canvas. Ao arrastar o mapa, só o quadro atual fica visível; se a animação estiver rodando, os demais voltam ao parar.
3. **Leitura no ponto.** Para o ponto escolhido, o site baixa um ladrilho de 256 px centrado nele (`/256/7/{lat}/{lon}/2/0_0.png`), decodifica as cores para dBZ e agrega em blocos de 3 × 3 pixels. A cobertura vem de `/v2/coverage/0/256/7/{lat}/{lon}/0/0_0.png`. A chuva mais próxima é o pixel significativo mais perto do centro que tenha vizinhança suficiente para não ser ruído; a direção e a distância saem da posição desse pixel. O mesmo cálculo é feito no quadro de três passos antes, para mostrar a tendência.
4. **Satélite.** O site consulta o `DescribeDomains` do GIBS para a camada GOES-East GeoColor, descarta os horários mais recentes, mantém as últimas 8 imagens de 20 em 20 minutos e as carrega como fontes raster com zoom máximo 7.
5. **Previsão e avisos.** A previsão é uma única chamada ao Open-Meteo com dados atuais, 24 horas horárias (temperatura, chuva e probabilidade) e 7 dias (condição, extremos, nascer/pôr do sol e probabilidade máxima). Os avisos do INMET são baixados uma vez a cada 10 minutos; os polígonos vão para o mapa e o painel testa se o ponto está dentro de cada um. A temperatura das capitais é uma chamada separada ao Open-Meteo com todos os pontos de uma vez.
6. **Atualizações.** Um temporizador verifica a cada 20 segundos o que venceu: radar (2 min), avisos (10 min), previsão e capitais (15 min) e satélite (10 min, só se já tiver sido aberto). Com a aba oculta, nada é atualizado; ao voltar, a verificação roda na hora.

## Personalização

Tudo está em `index.html`. Os nomes abaixo são fáceis de encontrar por busca no arquivo.

| O que mudar | Onde |
| --- | --- |
| Nome do site | `<title>` e `<h1 class="brand">` |
| Lugar inicial | `S.place`; o padrão é São Paulo. Para voltar ao padrão, apague `varredura:lugar` do `localStorage` |
| Intervalos de atualização | função `tick()`, no fim do script |
| Limite de requisições ao RainViewer | `rvSlot()`: `rvStamps.length < 92` e a janela de 60,5 s |
| Alcance da leitura no ponto | constante `126` em `nearest()`, em pixels do ladrilho de zoom 7 |
| Cidades do mapa | lista `CAPITAIS` |
| Cores e tipografia | variáveis CSS em `:root` |
| Variáveis da previsão | parâmetros de `q` em `loadForecast()` |
| Endereço dos avisos | `loadAvisos()` |
| Chave do lugar salvo | `varredura:lugar` |

## Acessibilidade e compatibilidade

- Layout de uma coluna no celular e em telas estreitas; a partir de 960 px, mapa à direita e painel com rolagem própria à esquerda. O mapa tem altura mínima de 500 px e o painel fica abaixo dele no celular.
- Controles nativos para reprodução, linha do tempo e camadas; busca operável por teclado, com `aria-activedescendant`, setas e Esc; rótulos em todos os botões; foco visível; a região de condições atuais é `aria-live="polite"`; gráficos e ícones têm descrição textual equivalente.
- A animação do radar só começa por ação do usuário, nunca ao carregar a página. Animações de CSS são desligadas quando o sistema pede menos movimento.
- A escolha de um ponto no mapa depende de clique ou toque. Quem usa só teclado pode escolher cidades pela busca e pelo botão de localização, mas não apontar coordenadas arbitrárias.
- Navegadores atuais com suporte a WebGL, `fetch`, `AbortSignal.timeout`, `createImageBitmap` e `ResizeObserver` (versões recentes de Chrome/Edge, Firefox e Safari). Não foi testado em navegadores antigos nem em navegadores embutidos de aplicativos.

## Estrutura do repositório

```text
.
├── index.html   # site completo: estilos, marcação e script
└── README.md
```

Dentro de `index.html`, nesta ordem: estilos; ícones SVG; estrutura da página; script com configuração e utilidades, mapa e estilo, linha do tempo, leitura do radar, avisos, previsão, busca, eventos e atualização periódica.

## Estado e próximos passos

O projeto está funcional e é mantido como peça de portfólio e uso pessoal. Não há testes automatizados nem versão compilada.

Ideias para continuar:

- Testes de unidade para a decodificação de cores, a taxa de chuva e o teste de ponto em polígono.
- PWA com cache offline dos últimos quadros e do lugar escolhido.
- Notificações para avisos do INMET no ponto salvo.
- Mais satélites e canais (GOES-West, Himawari, infravermelho realçado) e uma animação mais longa.
- Camada de raios e de acumulados de chuva; observações de estações do INMET onde houver dados abertos.
- Tema claro e um seletor de acessibilidade para escolher o ponto por coordenadas digitadas.
- Caso as restrições do RainViewer passem a pesar, estudar um servidor próprio compatível com a API v2, como o [LibreWXR](https://github.com/JoshuaKimsey/LibreWXR).

## Aviso legal

Projeto independente, sem vínculo com o RainViewer/MeteoLab, a NASA, a NOAA, o Open-Meteo, o OpenFreeMap, o OpenStreetMap ou o INMET. Os dados são fornecidos no estado em que se encontram, podem atrasar, falhar ou ser interrompidos, e não há qualquer garantia de exatidão ou disponibilidade. Não use este site como única fonte para decisões de segurança, operações ou proteção de vidas. Para informações oficiais, consulte o INMET e a Defesa Civil do seu estado; em emergência, ligue 199.

## Créditos

- **Radar:** [RainViewer](https://www.rainviewer.com/), MeteoLab Inc.
- **Satélite:** NASA Global Imagery Browse Services (GIBS), parte do ESDIS; imagens GOES-East da NOAA/NESDIS.
- **Previsão e geocodificação:** [Open-Meteo](https://open-meteo.com/).
- **Geocodificação reversa e base cartográfica:** colaboradores do OpenStreetMap; [Nominatim](https://nominatim.org/); OpenFreeMap e OpenMapTiles.
- **Avisos meteorológicos:** INMET.
- **Biblioteca de mapas:** MapLibre GL JS. **Tipografia:** Archivo, do Google Fonts.

## Licença

Ainda não foi definida uma licença para o código deste repositório. Se a intenção for permitir reuso livre, uma opção simples é adicionar um arquivo `LICENSE` com a licença MIT. Os dados, imagens de radar e satélite, tiles e textos de avisos não pertencem ao projeto e continuam sujeitos aos termos e às exigências de atribuição de cada provedor listado em [Fontes de dados](#fontes-de-dados).
