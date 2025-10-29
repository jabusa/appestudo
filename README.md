# Inglês Diário - App de Ensino de Inglês

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-Android-green)
![React Native](https://img.shields.io/badge/React%20Native-0.81-61dafb)
![Expo](https://img.shields.io/badge/Expo-~54.0-000020)

Aplicativo Android de ensino de inglês com foco em aprendizado progressivo através de lições interativas, exercícios de vocabulário, gramática, escuta, fala e quiz, com sistema de gamificação completo.

## 🆓 Acesso Livre

**O aplicativo é 100% gratuito e sem barreiras de acesso:**
- ✅ Sem necessidade de login ou cadastro
- ✅ Sem sistema de autenticação
- ✅ Todas as 30 lições disponíveis gratuitamente
- ✅ Sem anúncios (por enquanto)
- ✅ Modo offline completo

O app está preparado para monetização futura via Google AdMob, mas os anúncios estão **desabilitados por padrão**. Veja `ADMOB_SETUP.md` para instruções de ativação.

## 📱 Funcionalidades

### Aprendizado Progressivo
- **3 Níveis**: Básico, Intermediário e Avançado
- **30 Lições Totais**: 10 lições por nível
- **Sistema de Desbloqueio**: Complete 70% de um nível para desbloquear o próximo

### Exercícios Interativos
- 📚 **Vocabulário**: Aprenda palavras com áudio TTS
- 💬 **Frases Modelo**: Contextualize o vocabulário em frases reais
- 🎧 **Listening**: Ouça e transcreva frases em inglês
- 🎤 **Speaking**: Grave sua pronúncia e receba feedback
- 📝 **Quiz**: Teste seus conhecimentos com questões de múltipla escolha

### Gamificação
- ⭐ **Sistema de XP**: Ganhe pontos em cada exercício
- 🔥 **Streak Diário**: Mantenha uma sequência de dias estudando
- 🏆 **Conquistas**: Desbloqueie medalhas por marcos alcançados
- 📊 **Ranking Local**: Acompanhe seu progresso e estatísticas

### Recursos Técnicos
- 🔊 **Text-to-Speech**: Pronúncia nativa em inglês
- 🎙️ **Speech-to-Text**: Reconhecimento de voz para exercícios de fala
- 💾 **Modo Offline**: Todo conteúdo disponível localmente
- ⚙️ **Configurações**: Ajuste velocidade do TTS, volume e mais

## 🏗️ Arquitetura

### Stack Tecnológico
- **Framework**: React Native com Expo
- **Linguagem**: TypeScript
- **Navegação**: Expo Router (file-based routing)
- **Estado Global**: Zustand
- **Storage**: AsyncStorage
- **TTS/STT**: expo-speech, expo-av

### Estrutura do Projeto

```
ingles-diario/
├── app/                      # Telas (Expo Router)
│   ├── (tabs)/              # Navegação por tabs
│   │   ├── index.tsx        # Home/Dashboard
│   │   ├── lessons.tsx      # Lista de lições
│   │   ├── ranking.tsx      # Ranking e estatísticas
│   │   └── settings.tsx     # Configurações
│   ├── lesson/
│   │   └── [id].tsx         # Tela de lição dinâmica
│   └── _layout.tsx          # Layout raiz
├── components/              # Componentes reutilizáveis
│   ├── VocabularySection.tsx
│   ├── PhrasesSection.tsx
│   ├── ListeningExercise.tsx
│   ├── SpeakingExercise.tsx
│   ├── QuizSection.tsx
│   └── LessonSummary.tsx
├── services/                # Lógica de negócio
│   ├── contentService.ts    # Gerenciamento de conteúdo
│   ├── ttsService.ts        # Text-to-Speech
│   ├── sttService.ts        # Speech-to-Text
│   ├── storageService.ts    # AsyncStorage
│   └── gamificationService.ts # Sistema de pontos e conquistas
├── store/                   # Estado global (Zustand)
│   ├── userStore.ts         # Progresso do usuário
│   └── settingsStore.ts     # Configurações
├── content/                 # Conteúdo das lições (JSON)
│   ├── basic.json
│   ├── intermediate.json
│   └── advanced.json
├── constants/               # Constantes e configurações
│   └── gamification.ts
├── types/                   # TypeScript types
│   └── index.ts
└── assets/                  # Imagens e ícones
```

## 🚀 Como Executar

### Pré-requisitos
- Node.js 18+ instalado
- Expo CLI instalado globalmente: `npm install -g expo-cli`
- Android Studio (para emulador) ou dispositivo Android físico
- Expo Go app instalado no dispositivo (para preview)

### Instalação

1. Clone o repositório ou extraia os arquivos
2. Instale as dependências:

```bash
cd ingles-diario
npm install
```

3. Inicie o servidor de desenvolvimento:

```bash
npm start
```

4. Execute no Android:

```bash
npm run android
```

Ou escaneie o QR code com o Expo Go no seu dispositivo Android.

## 📦 Build para Produção

### Configurar EAS Build

1. Instale o EAS CLI:

```bash
npm install -g eas-cli
```

2. Faça login na sua conta Expo:

```bash
eas login
```

3. Configure o projeto:

```bash
eas build:configure
```

### Gerar APK (Preview)

```bash
npm run build:preview
```

### Gerar AAB (Play Store)

```bash
npm run build:android
```

O build será processado nos servidores da Expo e você receberá um link para download do arquivo `.aab` pronto para publicação na Google Play Store.

## 📚 Conteúdo das Lições

### Nível Básico (10 lições)
1. Greetings and Introductions
2. Colors and Numbers
3. Family
4. Days and Months
5. Food and Drinks
6. Daily Routine
7. Places in the City
8. Clothes
9. Weather
10. Transportation

### Nível Intermediário (10 lições)
1. Daily Routine (Present Simple)
2. Past Simple (regular verbs)
3. Future with "will" and "going to"
4. Comparatives and Superlatives
5. Present Perfect
6. Modal Verbs (can, should, must)
7. Prepositions of Place and Time
8. Questions (Wh-questions)
9. Countable and Uncountable Nouns
10. Giving Directions

### Nível Avançado (10 lições)
1. Conditionals (First & Second)
2. Phrasal Verbs 1
3. Phrasal Verbs 2
4. Passive Voice
5. Reported Speech
6. Relative Clauses
7. Advanced Vocabulary (Business)
8. Idioms and Expressions
9. Formal vs Informal English
10. Complex Sentences

## 🎮 Sistema de Gamificação

### Pontos (XP)
- Vocabulário: 5 XP por item
- Frases: 5 XP por item
- Listening (correto): 20 XP
- Speaking (correto): 30 XP
- Quiz: 15 XP por questão correta
- Bônus de conclusão: 50 XP

### Conquistas
- 🎯 **Primeiro Passo**: Complete a primeira lição
- 🔥 **Semana Forte**: Mantenha 7 dias de streak
- ⭐ **Mestre do Básico**: Complete todas as lições do Basic
- 🌍 **Poliglota**: Complete todas as 30 lições
- 💯 **Perfeccionista**: Obtenha 100% em 5 lições
- 🏃 **Maratonista**: Complete 5 lições em um dia

## ⚙️ Configurações

### Ajustes Disponíveis
- **Velocidade do TTS**: Lento (0.75x), Normal (1x), Rápido (1.25x)
- **Volume**: Controle deslizante de 0-100%
- **Resetar Progresso**: Opção para recomeçar do zero

## 🔧 Troubleshooting

### Problemas Comuns

**Erro ao iniciar o app:**
```bash
npm run reset
npm start
```

**Permissões de microfone não funcionam:**
- Verifique se as permissões estão configuradas em `app.json`
- No Android, vá em Configurações > Apps > Inglês Diário > Permissões

**TTS não funciona:**
- Certifique-se de que o dispositivo tem vozes em inglês instaladas
- Vá em Configurações do Android > Idioma e entrada > Text-to-speech

## 💰 Monetização

### Status Atual
- ❌ **Anúncios desabilitados** - O app não exibe propagandas
- ✅ **SDK AdMob integrado** - Pronto para ativação futura
- ✅ **Funções preparadas** - Basta configurar IDs e ativar

### Como Ativar Anúncios

Após publicar o app na Play Store, siga o guia completo em **`ADMOB_SETUP.md`** para:
1. Criar conta no Google AdMob
2. Registrar o app e criar blocos de anúncios
3. Configurar App ID e Ad Unit IDs
4. Ativar anúncios mudando `ADS_ENABLED = true`
5. Gerar novo build e atualizar na Play Store

### Tipos de Anúncios Preparados
- 🎯 **Banner** - Parte inferior da tela inicial
- 📺 **Intersticial** - Entre lições (a cada 3 lições)
- 🎁 **Recompensado** - Para bônus e dicas extras

## 📄 Licença

Este projeto foi desenvolvido como MVP (Minimum Viable Product) para demonstração de funcionalidades de ensino de inglês com React Native e Expo.

## 🤝 Contribuindo

Para melhorias futuras, considere:
- Integração com API de Speech-to-Text real (Google Cloud Speech)
- Backend com Firebase para ranking global
- Mais níveis e conteúdo
- Exercícios de escrita
- Sistema de revisão espaçada (spaced repetition)
- Suporte para iOS

## 📞 Suporte

Para dúvidas ou problemas, abra uma issue no repositório do projeto.

---

**Desenvolvido com ❤️ para aprendizado de inglês**
