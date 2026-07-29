# Guia ENEM 2026

Aplicativo móvel de preparação para o ENEM, desenvolvido com **React Native**, **Expo SDK 56** e **TypeScript**.

O projeto permite resolver provas anteriores, criar simulados por área, acompanhar o tempo de realização, salvar atividades em andamento e consultar o histórico de desempenho.

> Projeto educacional e não oficial. Não possui vínculo com o Inep, o MEC ou os responsáveis pela API ENEM.

## Índice

- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Cobertura das provas](#cobertura-das-provas)
- [Tecnologias](#tecnologias)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Execução](#execução)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Fontes de dados](#fontes-de-dados)
- [Funcionamento offline](#funcionamento-offline)
- [Pontuação e resultados](#pontuação-e-resultados)
- [Matriz de referência](#matriz-de-referência)
- [Limitações conhecidas](#limitações-conhecidas)
- [Comandos úteis](#comandos-úteis)
- [Contribuição](#contribuição)
- [Avisos e créditos](#avisos-e-créditos)
- [Autor](#autor)

## Sobre o projeto

O **Guia ENEM 2026** foi criado como um projeto escolar de desenvolvimento para dispositivos móveis. Seu objetivo é oferecer uma experiência simples de estudo e prática com questões de edições anteriores do ENEM.

O usuário pode:

- selecionar uma prova por ano;
- responder às questões em sequência;
- pausar uma atividade e continuar depois;
- acompanhar o tempo gasto;
- gerar simulados curtos;
- filtrar simulados por área do conhecimento;
- consultar resultados gerais e por área;
- acessar um resumo da Matriz de Referência do ENEM.

## Funcionalidades

### Provas anteriores

- Edições disponíveis entre **2009 e 2025**.
- Navegação questão por questão.
- Apresentação de enunciado e alternativas.
- Progresso salvo automaticamente.
- Retomada da atividade pela tela inicial.
- Identificação das questões anuladas presentes nos dados locais.

### Simulados

- Simulados com 10, 20, 30, 40 ou 50 questões.
- Seleção por área:
  - Todas as áreas;
  - Linguagens;
  - Ciências Humanas;
  - Ciências da Natureza;
  - Matemática.
- Questões selecionadas e embaralhadas pelo aplicativo.

### Cronômetro

- Exibição do tempo decorrido durante a atividade.
- Preservação do tempo ao pausar.
- Registro da duração no histórico.

### Histórico e relatórios

- Armazenamento local dos resultados recentes.
- Percentual geral de acertos.
- Quantidade de acertos e total de questões.
- Duração da atividade.
- Desempenho separado por área do conhecimento.

### Configurações

- Modo claro e escuro.
- Persistência das preferências no aparelho.
- Opção para limpar histórico e progresso.

## Cobertura das provas

| Período | Origem | Disponibilidade |
|---|---|---|
| 2009 a 2023 | API comunitária `enem.dev` | Requer internet na primeira abertura e utiliza cache local depois do carregamento |
| 2024 e 2025 | Arquivos JSON incluídos no projeto | Disponível offline desde a instalação |

As provas locais de 2024 e 2025 foram estruturadas a partir dos seguintes cadernos regulares:

- 1º dia: Caderno 1 Azul;
- 2º dia: Caderno 7 Azul.

## Tecnologias

- React Native
- Expo SDK 56
- TypeScript
- React 19.2.3
- React Native 0.85.2
- AsyncStorage
- Fetch API

## Pré-requisitos

Antes de executar o projeto, instale:

- [Node.js](https://nodejs.org/)
- npm, incluído com o Node.js
- [Git](https://git-scm.com/)
- [Expo Go](https://expo.dev/go), para testar em um celular físico

Para utilizar um emulador Android, também é necessário instalar e configurar o Android Studio e o Android SDK.

## Instalação

Clone o repositório:

```bash
git clone https://github.com/EnzoZago10/guia-enem-2026.git
```

Entre na pasta:

```bash
cd guia-enem-2026
```

Instale as dependências:

```bash
npm install
```

Alinhe as dependências com a versão do Expo:

```bash
npx expo install --fix
```

Verifique o projeto:

```bash
npx tsc --noEmit
npx expo-doctor
```

## Execução

Inicie o servidor de desenvolvimento:

```bash
npx expo start
```

Para iniciar limpando o cache do Metro:

```bash
npx expo start --clear
```

Depois disso, você pode:

- escanear o QR Code com o Expo Go;
- pressionar `a` no terminal para abrir no emulador Android configurado;
- pressionar `w` para tentar abrir a versão web.

> O funcionamento principal do projeto foi planejado para Android e Expo Go.

## Estrutura do projeto

```text
guia-enem-2026/
├── App.tsx
├── app.json
├── index.js
├── package.json
├── tsconfig.json
├── README.md
├── gitconfig.txt
├── extraction-report.json
└── src/
    └── data/
        ├── enem-2024.json
        └── enem-2025.json
```

### Arquivos principais

- `App.tsx`: interface, regras da atividade, cronômetro, histórico, cache e integração com as fontes de questões.
- `src/data/enem-2024.json`: base local da prova de 2024.
- `src/data/enem-2025.json`: base local da prova de 2025.
- `extraction-report.json`: diagnóstico produzido durante a estruturação dos arquivos locais.
- `gitconfig.txt`: anotações e comandos utilizados no desenvolvimento do projeto.

## Fontes de dados

### API ENEM

As provas de 2009 a 2023 são carregadas da API comunitária:

- Site: [enem.dev](https://enem.dev/)
- Repositório: [yunger7/enem-api](https://github.com/yunger7/enem-api)
- Base utilizada pelo aplicativo: `https://api.enem.dev/v1`

Endpoints utilizados:

```text
GET /exams
GET /exams/{year}/questions?limit=50&offset={offset}
```

A aplicação consulta a primeira página e continua buscando as páginas seguintes em lotes de até 50 questões.

### Provas de 2024 e 2025

As edições de 2024 e 2025 estão armazenadas localmente em JSON. Isso evita que essas provas dependam da disponibilidade de uma API externa.

## Funcionamento offline

O projeto utiliza uma estratégia híbrida:

### 2024 e 2025

As questões já acompanham o projeto e podem ser abertas sem internet.

### 2009 a 2023

Na primeira abertura de uma edição, o aplicativo consulta a API e salva a prova no armazenamento local. Em uma abertura posterior, o cache pode ser utilizado caso a API ou a conexão não esteja disponível.

O progresso, o histórico e as configurações também são armazenados localmente por meio do AsyncStorage.

> AsyncStorage não é um armazenamento criptografado. O projeto não deve guardar senhas, tokens ou informações pessoais sensíveis nele.

## Pontuação e resultados

A pontuação exibida é calculada pelo percentual simples de acertos:

```text
percentual = acertos / total de questões × 100
```

Questões marcadas como anuladas na base local são contabilizadas como acerto.

O relatório por área utiliza o mesmo cálculo, considerando somente as questões da respectiva área.

> O percentual apresentado **não representa uma nota TRI oficial**. O projeto não possui os parâmetros psicométricos necessários para reproduzir o cálculo oficial do ENEM.

## Matriz de referência

O aplicativo inclui um guia resumido com:

- eixos cognitivos comuns;
- áreas do conhecimento;
- visão geral de competências.

As questões não são associadas automaticamente às habilidades H1-H30. Os arquivos utilizados não fornecem esse vínculo de forma confiável, portanto o projeto evita apresentar classificações estimadas como oficiais.

## Limitações conhecidas

- Algumas questões de 2024 e 2025 dependem de imagens, mapas, gráficos, tabelas ou fórmulas presentes nos cadernos originais.
- Alguns elementos visuais dos PDFs não foram convertidos em imagens individuais para o aplicativo.
- Em questões cuja segmentação automática das alternativas não foi considerada segura, a base pode apresentar uma mensagem orientando a consulta ao caderno original.
- Nas questões de língua estrangeira de 2024 e 2025, o projeto utiliza Inglês como opção padrão.
- A disponibilidade das edições de 2009 a 2023 depende da API na primeira abertura.
- Resultados e progresso ficam somente no aparelho; não existe conta de usuário ou sincronização em nuvem.
- O cálculo apresentado é percentual simples, não TRI.

## Comandos úteis

Instalar dependências:

```bash
npm install
```

Verificar tipos:

```bash
npx tsc --noEmit
```

Verificar o ambiente Expo:

```bash
npx expo-doctor
```

Iniciar limpando o cache:

```bash
npx expo start --clear
```

Executar no Android:

```bash
npx expo start --android
```

Fluxo básico do Git:

```bash
git pull
git add .
git commit -m "feat: descreva a alteração"
git push
```

## Contribuição

Contribuições são bem-vindas. Para contribuir:

1. faça um fork do repositório;
2. crie uma branch para sua alteração;
3. implemente e teste a mudança;
4. crie um commit descritivo;
5. envie a branch ao seu fork;
6. abra um Pull Request explicando a alteração.

Exemplo:

```bash
git checkout -b feat/nova-funcionalidade
git add .
git commit -m "feat: adiciona nova funcionalidade"
git push origin feat/nova-funcionalidade
```

Antes de enviar uma contribuição, execute:

```bash
npx tsc --noEmit
npx expo-doctor
```

## Possíveis melhorias futuras

- revisão detalhada das respostas;
- caderno de erros;
- favoritos;
- suporte completo a imagens das questões locais;
- escolha entre Inglês e Espanhol;
- filtros por competência e habilidade;
- banco SQLite para cache e histórico;
- sincronização opcional entre dispositivos;
- testes automatizados;
- separação do `App.tsx` em telas, componentes, serviços e hooks.

## Avisos e créditos

- Este aplicativo é um projeto educacional independente.
- ENEM, Inep e MEC são mencionados apenas para identificar o exame e as fontes públicas utilizadas.
- A API `enem.dev` é um projeto comunitário independente e possui sua própria licença e documentação.
- Antes de redistribuir dados, publicar o aplicativo ou utilizá-lo comercialmente, consulte as condições das fontes e dependências utilizadas.

## Autor

Desenvolvido por **Enzo Zago**.

- GitHub: [@EnzoZago10](https://github.com/EnzoZago10)
- Repositório: [guia-enem-2026](https://github.com/EnzoZago10/guia-enem-2026)

---

Se este projeto ajudou nos seus estudos ou no seu aprendizado de React Native, considere deixar uma estrela no repositório.
