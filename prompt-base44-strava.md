# Prompt Base44: gerador de artes e vídeos a partir do Strava

Cole os três prompts em sequência, no mesmo projeto. Só avance quando o checklist da etapa anterior passar.

## Antes de colar: preparação no Strava

1. Acesse https://www.strava.com/settings/api e crie o aplicativo.
2. Em "Authorization Callback Domain", informe somente o domínio publicado do app no Base44, sem `https://` e sem barra final. Como o domínio só existe depois da primeira publicação, use `localhost` provisoriamente e troque depois.
3. Copie o Client ID e o Client Secret. Grave os dois somente na área de Secrets do Base44, com os nomes `STRAVA_CLIENT_ID` e `STRAVA_CLIENT_SECRET`. Nunca cole o Client Secret no chat do Base44.

---

## PROMPT 1 de 3: fundação e conexão com o Strava

```text
Crie um web app em português do Brasil, mobile-first, que transforma minhas atividades do Strava em imagens e vídeos animados para o Instagram. O nome provisório é "TRAÇO" e deve ficar em uma única constante APP_NAME.

Nesta etapa construa apenas: estrutura, identidade visual, login, conexão real com o Strava, lista de atividades e entrada manual. Não construa ainda os layouts nem a exportação. Não use dados falsos no lugar da API: se algo falhar, mostre o erro.

1. ACESSO
- App privado, com o login nativo do Base44. Toda função de backend exige usuário autenticado e retorna 401 sem ele.
- É um teste pessoal com um único atleta conectado. Não crie planos, pagamentos, landing page nem painel administrativo.

2. IDENTIDADE VISUAL
- Estilo editorial esportivo: fundo #EFEBE3, texto #111111, destaque #FF4F00, cinza secundário #6B675F, bordas de 1px em #111111, cantos retos, sem sombras e sem gradientes.
- Fontes do Google Fonts: Anton (nome do app e números das etapas), Inter (interface), Space Mono (dados técnicos).
- Coluna única centralizada, largura máxima de 520px, padding de 16px. Botões com altura mínima de 48px e texto de inputs com no mínimo 16px.
- Tela principal única com três etapas numeradas: "01 Carregar atividade", "02 Formato e layout", "03 Estilo". Nas etapas 02 e 03, mostre por enquanto apenas o título e "Disponível na próxima etapa".
- Não use logotipos, nomes ou elementos visuais de marcas esportivas.

3. ETAPA 01: CARREGAR ATIVIDADE
- Controle segmentado: STRAVA | MANUAL.
- Estado desconectado: botão "Connect with Strava", seguindo as diretrizes de marca do Strava (https://developers.strava.com/guidelines).
- Estado conectado: ícone de confirmação, nome do atleta, botões "Recarregar atividades" e "Desconectar".
- Filtros da lista: TODAS | CORRIDA | TRILHA | CAMINHADA.
- Cada item mostra selo do tipo, nome, data, distância, tempo e pace (corrida) ou ganho de elevação (trilha e caminhada). O item selecionado fica destacado.
- Botão "Carregar mais" ao final da lista.
- Seletor de unidade km | mi, com km como padrão, lembrado no navegador.
- MANUAL: tipo, data, distância em km, pace em min:seg, ganho de elevação em metros e título. O tempo total é calculado (distância x pace) e somente leitura. No pace, digitar 530 vira 5:30.
- Abaixo, um resumo da atividade selecionada.
- Trate os estados: carregando, vazio, filtro sem resultado, erro, conexão expirada, permissão insuficiente e limite de uso atingido.

4. ENTIDADES
StravaConnection: user_id, athlete_id, athlete_name, access_token, refresh_token, expires_at (epoch em segundos), scope.
OAuthState: state, user_id, expires_at, used (booleano).
- Nas duas entidades, bloqueie leitura, criação, edição e exclusão pelo cliente. Somente funções de backend acessam, via service role, sempre filtrando pelo user_id do usuário autenticado.
- Não crie entidade para atividades. Elas ficam apenas na memória da tela e nunca são gravadas no banco, em localStorage ou em logs.

5. FUNÇÕES DE BACKEND
Leia STRAVA_CLIENT_ID e STRAVA_CLIENT_SECRET dos Secrets, dentro do handler. Se faltarem, retorne erro claro dizendo qual falta. Nunca envie client secret, access token ou refresh token ao frontend, nem os escreva em logs.

Centralize estas constantes em um único lugar, porque o Strava anunciou mudança da URL base:
AUTH_URL = https://www.strava.com/oauth/authorize
TOKEN_URL = https://www.strava.com/oauth/token
DEAUTH_URL = https://www.strava.com/oauth/deauthorize
API_BASE = https://www.strava.com/api/v3
Envie o access token sempre no header Authorization: Bearer, nunca em query string ou corpo.

a) stravaStart
- Gera state aleatório criptograficamente seguro, grava em OAuthState com validade de 10 minutos e retorna a URL de autorização.
- Parâmetros: client_id, response_type=code, redirect_uri, approval_prompt=auto, scope=read,activity:read_all, state.
- redirect_uri = origem do app + /strava/callback. Valide a origem recebida contra o domínio do próprio app.

b) stravaExchange
- Recebe code, state e scope. Confirma que o state existe, pertence ao usuário, não expirou e não foi usado, e então o marca como usado.
- Se scope não contiver activity:read_all nem activity:read, retorna o código "missing_scope".
- Troca o code por tokens em TOKEN_URL (grant_type=authorization_code) e cria ou atualiza StravaConnection.
- Retorna apenas o nome do atleta.

c) stravaStatus
- Retorna apenas connected e athlete_name.

d) stravaActivities
- Parâmetros: page, per_page (padrão 30, máximo 100), after e before opcionais em epoch.
- Chama GET {API_BASE}/athlete/activities.
- Retorna o formato normalizado: id, name, type, date, startTime, distanceM, movingTimeSec, elevGainM, elevHighM, avgHr, polyline (map.summary_polyline), startLatLng. Campo ausente retorna null, nunca zero.
- date e startTime saem do texto de start_date_local, sem conversão de fuso.
- Retorne também hasMore, calculado sobre a quantidade recebida do Strava antes do filtro de tipos.
- Classificação por sport_type: TrailRun = trail; Run e VirtualRun = run; Hike e Walk = hike; os demais são descartados.

e) stravaStreams
- Recebe activityId. Chama GET {API_BASE}/activities/{id}/streams?keys=distance,altitude,heartrate,velocity_smooth&key_by_type=true
- Reduz cada série a no máximo 200 pontos, preservando o primeiro e o último, e retorna elevProfile, hrProfile e paceProfile como listas de [distância em metros, valor]. Série inexistente retorna null.
- O frontend chama esta função só quando a atividade é selecionada, uma única vez por atividade na sessão.

f) stravaDisconnect
- Renova o token se necessário, revoga em DEAUTH_URL e apaga a StravaConnection do usuário. Se a revogação falhar, apaga a conexão local e avisa que o acesso também pode ser removido em strava.com/settings/apps.

Rotina compartilhada getValidToken:
- Se expires_at estiver a menos de 5 minutos, renova com grant_type=refresh_token e salva access_token, refresh_token e expires_at novos. O refresh_token pode mudar a cada renovação: use sempre o último recebido.
- Se a renovação for rejeitada como inválida, apaga a conexão e retorna o código "reconnect_required". Falha de rede ou erro 5xx não apaga a conexão.
- Ao receber 429, não tente de novo automaticamente. Retorne "rate_limited" e mostre: "Limite do Strava atingido. Tente novamente em cerca de 15 minutos. Se persistir, o limite diário reinicia à meia-noite UTC."

6. PÁGINA /strava/callback
- Lê code, scope, state e error da URL e remove esses parâmetros do endereço.
- Se error=access_denied, informa que a autorização foi cancelada e oferece nova tentativa.
- Chama stravaExchange uma única vez, mesmo se o componente montar duas vezes, e volta à tela principal com as atividades carregadas.
- Se a sessão do Base44 tiver expirado, pede login e recomeça a conexão.

7. PRIVACIDADE
- Os dados do Strava não podem ser enviados a nenhum modelo de IA nem a serviços de analytics.
- Inclua o crédito "Powered by Strava" e, na atividade selecionada, o link "View on Strava" para https://www.strava.com/activities/{id}.

8. ACEITE
- Conectar, listar, filtrar, carregar mais, selecionar, recarregar a página mantendo a conexão, e desconectar.
- Nenhum token aparece nas respostas de rede vistas no navegador.
- Outro usuário logado não enxerga a minha conexão.
Ao terminar, informe a redirect_uri exata em uso e o domínio que devo cadastrar no Strava.
```

**Checklist:** publique o app, cadastre o domínio publicado no Strava e teste pela URL publicada. O preview do editor pode usar outro domínio e falhar no callback.

---

## PROMPT 2 de 3: motor de animação, layouts e exportação

```text
Mantenha intacto tudo o que já funciona, em especial a conexão com o Strava. Agora construa as etapas 02 e 03: prévia animada, layouts diários, foto ou vídeo de fundo e exportação. Todo o processamento de mídia ocorre no navegador. Nenhuma foto ou vídeo é enviado a servidor.

1. ARQUITETURA DO MOTOR
- Um único canvas 2D. Crie a função pura render(ctx, tempoMs, estado), que desenha o quadro exato daquele instante. A prévia e a exportação usam a mesma função. Não use animação por CSS nem captura de tela do DOM.
- Coordenadas lógicas com 360 de largura e escala 3x na saída:
  FEED 3:4: 360x480 lógico, saída 1080x1440
  STORY 9:16: 360x640 lógico, saída 1080x1920
  REELS 9:16: 360x640 lógico, saída 1080x1920
- Área segura do texto (x, y, largura, altura): FEED 24,40,312,400. STORY 24,84,312,472. REELS 24,84,286,422.
- Duração de 10 segundos a 30 fps. A entrada termina em cerca de 3 segundos e o restante fica legível, com zoom lento na foto de fundo.
- Easing principal: r>=1 ? 1 : 1 - 2^(-10r). Para etiquetas, use um easing com leve ultrapassagem.
- Números contam de zero ao valor final. A rota se desenha do início ao fim com um ponto na ponta.
- O último quadro mostra os valores exatos da atividade.
- Aguarde o carregamento das fontes antes de desenhar e de exportar. Reduza a fonte quando um valor não couber: nada pode ser cortado ou sobreposto, inclusive em 100,00 km ou 12:34:56.
- Respeite prefers-reduced-motion na prévia, mostrando o quadro final com um botão de reproduzir.

2. ROTA
- Decodifique a polyline no formato Google (precisão 5). Projete com x = lng * cos(latitude média) e y = -lat, e ajuste à caixa preservando a proporção.
- Sem mapa de fundo: só o traçado. Sem GPS, os layouts que dependem de rota ficam desabilitados com explicação, e os demais omitem a rota sem deixar buraco.
- Adicione a opção "Ocultar início e fim da rota", ligada por padrão, que remove 200 metros de cada ponta para não revelar meu endereço. Se a rota for curta demais para o corte, não a desenhe.

3. ETAPA 02: FORMATO E LAYOUT
- Seletor Feed 3:4 | Story 9:16 | Reels 9:16.
- Checkbox "Mostrar guia do Instagram", que só aparece na prévia e nunca no arquivo. Zonas lógicas cobertas pela interface: STORY topo 0 a 73 e base 567 a 640. REELS topo 0 a 73, base 513 a 640 e coluna direita x 310 a 360 entre y 333 e 513.
- Faixa horizontal de miniaturas, cada uma desenhada em canvas com o layout e os dados reais.
- Prévia grande, em loop, com altura máxima de 62vh.
- Botões "Adicionar foto/vídeo" e "Redefinir posição". Arrastar move o fundo, pinça ou roda do mouse aplica zoom de 1x a 4x, e a imagem sempre cobre o quadro.
- Antes de haver atividade selecionada, use dados de exemplo com o selo "EXEMPLO" e bloqueie a exportação.

LAYOUTS DIÁRIOS (composições próprias, sem marcas de terceiros)
1. PAINEL (padrão, dispensa foto): fundo sólido e linhas gigantes empilhadas, cada uma com ícone e valor: rota + distância, montanha + ganho, tempo, bandeira + altitude máxima, coração + FC média. Linha sem dado desaparece e as demais se redistribuem. Rodapé com data, tipo e nome do app.
2. LETREIRO: quatro faixas de texto enorme que ultrapassam as bordas e correm em sentidos alternados, repetindo distância, pace e tempo.
3. LARGO: distância em fonte extralarga de ponta a ponta no terço superior, pace e tempo nos cantos inferiores.
4. CAPA: capa de revista, com título enorme no topo, coluna de dados à esquerda e rota pequena abaixo.
5. TORRE: distância quebrada em duas linhas monumentais, inteiros em cima e decimais embaixo, com dados em texto vertical na lateral direita.
6. LATERAL: distância girada 90 graus ocupando a borda esquerda, dados no canto inferior direito.
7. CARTAZ (exige rota): distância no topo, rota grande no centro com o trecho futuro apagado e o percorrido na cor de destaque, linha divisória e três métricas embaixo.
8. ETIQUETAS: cápsulas arredondadas levemente inclinadas que caem uma a uma com distância, elevação, tempo e pace.
9. POLAROID: foto em moldura branca inclinada, com data, distância e métricas na margem inferior.
10. CADERNO: papel quadriculado, foto presa com fita, letra de marcador, seta desenhada e grifo sob a distância.
11. RELEVO (só trilha e caminhada): curvas de nível procedurais ao fundo e cartão colorido com distância, ganho, tempo, pace e perfil de elevação animado.
Em corrida, a métrica principal após a distância é o pace. Em trilha e caminhada, é o ganho de elevação.
Fontes: Anton, Archivo (com eixo de largura expandido), Inter, Space Mono e Permanent Marker, todas do Google Fonts.

4. ETAPA 03: ESTILO
Mostre somente os controles que afetam o layout atual:
- Título ou local (se vazio, usa a data), alinhamento, fundo preto, branco ou cinza.
- Cor de destaque: #D7FF3A, #FF4F00, #7FB2FF, #E8352B, #F4F4F0 e seletor livre. Ajuste o texto sobre a cor para manter contraste.
- Escurecer foto de 0 a 60%. Tema claro ou escuro.
- Para vídeo: controle do trecho de 10 segundos e opção de manter o som original. Vídeo mais curto que 10 segundos repete.

5. EXPORTAÇÃO
- "Salvar imagem": PNG do quadro final em resolução cheia.
- "Salvar vídeo": MP4 H.264, 30 fps, cerca de 12 Mbps, gerado quadro a quadro com WebCodecs (VideoEncoder) e a biblioteca mp4-muxer. Cada quadro chama render(i * 1000 / 30). Não grave em tempo real neste caminho.
- Teste os codecs com VideoEncoder.isConfigSupported nesta ordem: avc1.640028, avc1.4d0028, avc1.640033, avc1.42003e. Controle a fila do encoder para não estourar a memória do celular.
- Com vídeo de fundo, posicione a fonte no instante exato de cada quadro e aguarde o quadro antes de desenhar. Codifique o áudio em AAC quando houver suporte. Se não houver, avise e exporte sem som.
- Sem WebCodecs, use canvas.captureStream(30) com MediaRecorder, avise que a qualidade pode variar e use a extensão correspondente ao formato realmente gravado.
- Modal com progresso real e botão Cancelar. Ao final, modal com prévia, "Compartilhar" (navigator.share com arquivo, quando disponível) e "Baixar".
- Detecte o navegador interno do Instagram e do WhatsApp e oriente a abrir no Safari ou Chrome.
- Libere object URLs, quadros e encoder ao concluir, cancelar ou falhar.

6. ACEITE
- O MP4 tem 10 segundos, 300 quadros, a resolução correta e abre no iPhone e no Android.
- Guia do Instagram, botões e selos não aparecem no arquivo final.
- Os 11 layouts funcionam nos 3 formatos, com e sem foto, e com dados ausentes.
- Trocar de atividade atualiza prévia e miniaturas sem recarregar a página.
```

---

## PROMPT 3 de 3: visão mensal, modo livre e recorte de pessoa

```text
Mantenha tudo o que já funciona e reutilize a mesma função render, a mesma exportação e a mesma conexão com o Strava.

1. MODO MENSAL
- Na etapa 01, adicione DIÁRIO | MENSAL. No mensal, a lista dá lugar a um seletor de mês com anterior e próximo, e aos filtros TODAS | CORRIDA + TRILHA | CAMINHADA.
- Entre os dias 1 e 9, o mês inicial é o anterior. A partir do dia 10, é o atual.
- Busque as atividades do mês com after e before, com margem de um dia em cada ponta, percorra todas as páginas com per_page=100 e filtre pela data local. Guarde cada mês em memória durante a sessão para não repetir chamadas.
- Totais: distância, tempo em movimento, ganho, número de atividades e pace médio (tempo total dividido pela distância total, nunca a média dos paces).
- Mês sem atividades mostra estado vazio.

Layouts mensais:
1. CALENDÁRIO: grade iniciando na segunda-feira, com um círculo por dia ativo proporcional à distância, acendendo em ordem, e painel de totais.
2. BLOCOS: cartões com total, atividades, tempo, ganho, pace e gráfico de barras por dia.
3. RECIBO: cupom que sai da impressora, com as atividades (no máximo 9, e depois "+ N outras"), total, código de barras decorativo e borda serrilhada.
4. GIGANTE: total do mês em número monumental e métricas no rodapé.
5. REVISTA: capa editorial com a atividade mais longa como chamada principal. Duração de 12 segundos.

2. MODO LIVRE
- Na etapa 02, adicione RÁPIDO | LIVRE. O livre vale para o modo diário.
- Elementos: data, título, rota, distância, pace, tempo, elevação, gráfico de altitude, gráfico de FC e gráfico de pace. Cada um pode ser ligado, arrastado e redimensionado na prévia.
- Guarde posições como fração da largura e da altura, para sobreviver à troca de formato.
- Guias de alinhamento magnéticas no centro e na área segura. Desfazer e refazer com 60 passos. Opção de restaurar o padrão.
- Estilo comum: fonte, cor, fundo do texto (nenhum, caixa, translúcido, sombra) e alinhamento.
- Salve no navegador apenas posições e estilo, nunca dados da atividade.

3. RECORTE DE PESSOA (beta, só fotos)
- Use MediaPipe Tasks Vision, InteractiveSegmenter com o modelo magic_touch, carregado apenas no primeiro uso e executado no aparelho.
- O usuário toca na pessoa. "Adicionar" e "Remover" refinam a máscara. Inclua desfazer, recomeçar e concluir.
- Ordem de desenho: foto, números, pessoa recortada. O número passa por trás do corpo.
- Disponível em LETREIRO, LARGO, CAPA, TORRE e LATERAL. Suavize a borda da máscara e mantenha o recorte alinhado ao mover, ampliar e exportar.
- Se o modelo não carregar, mostre o erro e mantenha o restante funcionando.

4. ACEITE
- O total mensal confere com a soma das atividades do mês, incluindo as do primeiro e do último dia.
- O modo livre mantém as posições ao alternar entre os três formatos.
- O recorte aparece igual na prévia, no PNG e no MP4.
- Nada das etapas 1 e 2 regrediu.
```
