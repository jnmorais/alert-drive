# Alert-Drive

Protótipo de aplicativo móvel que alerta o motorista sobre fadiga, com parâmetros diferentes por tipo de veículo: caminhão, ônibus e automóvel.

Trabalho de Conclusão de Curso de **Jean de Souza Morais**, curso de Sistemas de Informação do Centro Universitário Academia (UniAcademia), Juiz de Fora/MG. Orientador: **Romualdo Monteiro de Resende Costa**.

## Como funciona

Durante a viagem, o app acompanha o tempo de direção pelo GPS e faz verificações periódicas. Em cada verificação, o motorista tem 15 segundos para responder. Se não responder, o alerta sobe em três etapas (preventiva, obrigatória e máxima), com som, vibração, mensagem de voz e sinal visual cada vez mais intensos.

O app também lembra o motorista de fazer pausas, respeitando os tetos legais de tempo de direção de cada perfil.

### Perfis e valores padrão

| Parâmetro | Caminhão | Ônibus | Automóvel |
|---|---|---|---|
| Lembrete de pausa (tempo de direção acumulado) | 5h30 | 4h | 2h |
| Pausa mínima reconhecida | 30 min | 30 min | 15 min |
| Pré-aviso de pausa | 30 min antes | 30 min antes | 15 min antes |
| Intervalo de verificação (diurno) | 10 min | 10 min | 15 min |
| Intervalo de verificação (00h–06h ou pausa vencida) | 5 min | 5 min | 5 min |
| Janela de resposta | 15 s | 15 s | 15 s |
| Duração de cada etapa de escalonamento | 15 s | 10 s | 15 s |

## Limitações conhecidas

### Limites do escopo

São decisões do trabalho, não defeitos:

- O app **não mede sonolência real**. A "fadiga" é simulada pela ausência de resposta do motorista a uma verificação periódica.
- Os testes são feitos por **simulação com dados fictícios**. O projeto não exige nem incentiva testes com motorista real dirigindo.
- **Sem dados biométricos**: não usa câmera nem reconhecimento facial. Todos os dados ficam só no aparelho, sem envio para servidor.
- Com o veículo em movimento, o motorista **não precisa tocar no celular** (CTB, art. 252, parágrafo único). Ele responde dizendo "estou bem" ou "ok", com o reconhecimento de voz feito no próprio aparelho. A resposta por toque só é aceita com o veículo parado ou no modo simulação.
- Funciona sem internet.

### Limitações da versão atual

- **Sem segundo plano:** durante a viagem, a tela fica ligada e o app precisa ficar aberto. O app não funciona em segundo plano nem com a tela bloqueada.
- **Volume:** o app controla só o volume relativo do alerta (50%, 75% e 100% do volume do aparelho). Ele não garante a faixa de 50 a 90 dB e não avisa quando o volume de mídia do celular está baixo.
- **Voz sintetizada:** a faixa de frequência da mensagem de voz depende do sintetizador do Android e não é controlada pelo app. Os tons de alerta são gerados pelo projeto em 1.000 Hz e 2.500 Hz.
- **Reconhecimento de voz:** funciona só no aparelho, sem internet, e depende de o celular ter o pacote de idioma português instalado. O gesto no sensor de proximidade, previsto como opcional, não foi implementado.
- **Pausas:** o fracionamento de pausas previsto no CTB não é tratado. Só uma parada contínua igual ou maior que a pausa mínima do perfil zera o tempo de direção.
- **Testes das telas:** as telas não têm testes automatizados. Elas foram conferidas visualmente. A lógica de decisão (`src/core/`) tem 100% de cobertura, e o projeto todo tem 76,82% das linhas cobertas.
- **Vibração:** no aparelho testado (Moto G53, Android 14), a vibração dos alertas não foi acionada; a causa não foi identificada.
- **Plataforma:** só o Android foi testado. O iOS não é alvo do protótipo.
- Na abertura, a tela inicial mostra o perfil automóvel por uma fração de segundo antes de carregar o perfil salvo.

## Tecnologias

- [Expo](https://expo.dev) SDK 58 com React Native 0.88
- TypeScript 6 em modo strict
- Jest com `jest-expo` para os testes
- ESLint com `eslint-config-expo` e regras próprias do projeto
- Bibliotecas do Expo para GPS, áudio, mensagem de voz, banco local (SQLite), tela ligada e compartilhamento de arquivos
- `expo-speech-recognition` para o reconhecimento de voz no aparelho
- [EAS Build](https://expo.dev/eas) para gerar o aplicativo Android
- Plataforma-alvo: Android

## Instalação

### Requisitos

- **Celular:** Android 13 ou mais novo. O app instala a partir do Android 7, mas a resposta por voz usa o reconhecimento contínuo no próprio aparelho, que a biblioteca de reconhecimento só oferece a partir do Android 13.
- **Computador, para gerar o APK:** Node.js 24, npm e uma conta Expo com acesso ao projeto no EAS.

### Expo Go não suporta a resposta por voz

O Expo Go não inclui o módulo nativo de reconhecimento de voz. Por isso, o app deve ser instalado como aplicativo próprio, gerado pelo EAS Build, de uma das duas formas abaixo.

### APK preview

O app fica instalado sozinho no celular, sem depender do computador. É a forma indicada para usar e avaliar o protótipo.

```bash
npm install
npx eas-cli@27.6.0 login
npx eas-cli@27.6.0 build --profile preview --platform android
```

Ao final, o EAS mostra um link e um QR code para baixar o APK no celular. Na instalação, o Android pode pedir para permitir a instalação de apps de fontes desconhecidas.

### Development build

Serve para desenvolver, com o código carregado do computador.

```bash
npm install
npx eas-cli@27.6.0 login
npm run build:dev
```

Instale o APK gerado no celular e, depois, inicie o servidor:

```bash
npm run start:dev
```

Abra o app instalado e leia o QR code exibido no terminal. Se o computador e o celular estiverem em redes diferentes (por exemplo, computador no cabo e celular no Wi-Fi), use o túnel:

```bash
npm run start:dev:tunnel
```

## Reproduzindo os testes

### Testes automáticos

```bash
npm install
npm test
npm run test:coverage
```

Resultado esperado na versão atual:

- 59 suítes de teste e 698 testes, todos aprovados;
- 100% de cobertura em `src/core/`, a lógica de decisão do alerta;
- 76,82% das linhas cobertas no projeto todo (`src/`), porque as telas não têm teste automatizado.

O `npm run test:coverage` falha se a cobertura de `src/core/` ficar abaixo de 100%.

No Windows, rode a cobertura pelo PowerShell ou pelo Prompt de Comando. No Git Bash, a letra do disco aparece minúscula (`c:\`), e o Jest não reconhece `src/core/` na regra dos 100%. O comando então termina com "Coverage data for ./src/core/ was not found", mesmo com os testes aprovados.

Os seis cenários de simulação também fazem parte desses testes. Eles rodam nos três perfis, com o resultado esperado de cada um.

### Cenários de simulação no app

| Cenário | Situação simulada |
|---|---|
| S1 | Motorista responde sempre rápido |
| S2 | Motorista para de responder |
| S3 | Viagem longa sem pausa |
| S4 | Pausa válida e pausa curta demais |
| S5 | Viagem de madrugada |
| S6 | Dois episódios seguidos na etapa 2 ou acima |

**Todos de uma vez:**

1. Na tela inicial, toque em **Simulação**.
2. Em **Cenários automáticos**, toque em **Rodar os 6 cenários nos 3 perfis**.
3. O app roda as 18 combinações com os valores padrão de cada perfil e as respostas do roteiro, e mostra **Aprovado** ou **Reprovado** para cada uma.
4. Toque em **Ver relatório completo** para ver os detalhes, ou em **Exportar relatório (CSV)** ou **Exportar resumo (texto)** para salvar o resultado.

**Um cenário por vez, acompanhando na tela:**

1. Na tela inicial, escolha o perfil: caminhão, ônibus ou automóvel.
2. Toque em **Simulação** e escolha o roteiro, de S1 a S6.
3. Escolha a aceleração (por exemplo, `60×`, em que 1 s real equivale a 1 min simulado).
4. Em **Respostas**, escolha **Do roteiro** para que as respostas sigam o cenário, ou **Pelo toque** para responder você mesmo.
5. Toque em **Iniciar simulação** e acompanhe pela tela da viagem e pela tela de alerta.
6. Ao fim, encerre a viagem. Ela aparece em **Histórico**, de onde pode ser exportada em CSV.

Repita para os outros perfis e roteiros.

## Evidências

A pasta [`evidencias/`](evidencias/) guarda os resultados que comprovam os testes. O arquivo [`LEIAME.txt`](evidencias/LEIAME.txt) explica cada um e como reproduzi-los.

| Arquivo | Conteúdo |
|---|---|
| `testes.txt` | Saída do `npx jest --ci`: 59 suítes e 698 testes aprovados |
| `cobertura-resumo.txt` | Resumo da cobertura do projeto todo (reporter `text-summary` do Jest) |
| `cobertura-resumo.json` | Cobertura arquivo por arquivo (reporter `json-summary` do Jest), com 100% em `src/core/` |

Os resultados foram gerados na versão 1.0.1. Os seis cenários de simulação nos três perfis fazem parte da suíte, então o `testes.txt` também comprova a aprovação dos 18 casos.

## Versionamento

O projeto segue a numeração `MAIOR.MENOR.CORREÇÃO`. A versão fica no `app.json` (`expo.version`, exibida pelo Android) e no `package.json`. Cada versão tem uma tag no Git.

| Versão | Tag | Descrição | Commit |
|---|---|---|---|
| 1.0.0 | `v1.0.0` | Versão apresentada na defesa do TCC | `e524c90` |
| 1.0.1 | `v1.0.1` | Ajustes pedidos pela banca: declaração explícita da permissão de vibração e pasta de evidências | último commit dos ajustes |

Mudanças da versão 1.0.1:

- **Vibração:** a permissão `android.permission.VIBRATE` passou a ser declarada no `app.json`. A lista de permissões do Android era escrita à mão e não a incluía. O APK já recebia essa permissão pelo modelo do Expo, e agora a declaração não depende mais dele. A declaração **não resolveu a falha**: no aparelho testado, a vibração dos alertas continua sem funcionar (ver [Limitações da versão atual](#limitações-da-versão-atual)).
- **Evidências:** foi criada a pasta `evidencias/`, com o resultado da suíte e o resumo da cobertura.
- **Documentação:** este README ganhou as seções Instalação, Limitações conhecidas, Evidências e Versionamento.
- A lógica de decisão e os testes não mudaram.

Para ver o código de uma versão:

```bash
git checkout v1.0.0
```

## Scripts

| Comando | O que faz |
|---|---|
| `npm start` | Inicia o servidor de desenvolvimento do Expo |
| `npm run start:tunnel` | Inicia o Expo por túnel, para celular em outra rede |
| `npm run start:dev` | Inicia o servidor para o development build |
| `npm run start:dev:tunnel` | Inicia o servidor para o development build por túnel |
| `npm run build:dev` | Gera o development build Android no EAS |
| `npm run android` | Inicia o Expo e abre no Android |
| `npm run web` | Inicia a versão web, usada só para conferência visual das telas |
| `npm run web:export` | Gera a versão web em `dist/` |
| `npm test` | Roda os testes com Jest |
| `npm run test:coverage` | Roda os testes e gera o relatório de cobertura |
| `npm run lint` | Verifica o código com ESLint |
| `npm run typecheck` | Verifica os tipos com o TypeScript |
| `npm run generate:tones` | Gera os tons de alerta em `assets/sounds/` e confere as frequências |

## Estrutura

```
__tests__/          teste da configuração do app (ícones e tela de abertura)
assets/
  images/           ícones e logo
  sounds/           tons de alerta em WAV
evidencias/         resultados dos testes e da cobertura
scripts/            gerador dos tons de alerta e seu teste
src/
  app/              rotas do Expo Router (uma por tela)
  components/       componentes de interface reutilizados pelas telas
  core/             lógica de decisão em funções puras, sem React nem Expo
  screens/          telas: Perfil, Viagem, Alerta, Configurações, Histórico e Simulação
  services/         adaptadores para GPS, áudio, vibração, voz e tela ligada
    database/       abertura do banco SQLite e migrações
    eventLog/       registro das viagens e exportação em CSV
    preferences/    preferências salvas no aparelho
    response/       formas de o motorista responder: toque e voz
  simulation/       relógio acelerado, cenários fictícios e relatórios
  state/            estado global da viagem e ligação com os serviços
  testing/          apoio aos testes (banco SQLite em memória)
  text/             textos da interface e formatação
  theme/            cores, tipografia e tema claro/escuro
```
