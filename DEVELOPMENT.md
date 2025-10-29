# Guia de Desenvolvimento - Inglês Diário

## Estrutura de Dados

### Formato do Conteúdo (JSON)

Cada arquivo de nível (`basic.json`, `intermediate.json`, `advanced.json`) segue este formato:

```typescript
{
  "level": "Basic" | "Intermediate" | "Advanced",
  "lessons": [
    {
      "id": number,
      "title": string,
      "vocabulary": [
        { "en": string, "pt": string }
      ],
      "phrases": [
        { "en": string, "pt": string }
      ],
      "listening": {
        "text": string
      },
      "speaking": {
        "prompt": string,
        "expected": string
      },
      "quiz": [
        {
          "question": string,
          "options": [string, string, string],
          "answer": string
        }
      ]
    }
  ]
}
```

## Fluxo de Dados

### 1. Inicialização do App

```
App Start
  ↓
_layout.tsx (Root Layout)
  ↓
Load User Progress (userStore)
Load Settings (settingsStore)
  ↓
(tabs)/_layout.tsx (Tab Navigation)
  ↓
Home Screen
```

### 2. Fluxo de Lição

```
User selects lesson
  ↓
lesson/[id].tsx
  ↓
Load lesson from contentService
  ↓
Step 1: VocabularySection
  ↓
Step 2: PhrasesSection
  ↓
Step 3: ListeningExercise
  ↓
Step 4: SpeakingExercise
  ↓
Step 5: QuizSection
  ↓
Step 6: LessonSummary
  ↓
Update userStore (XP, streak, achievements)
  ↓
Save to AsyncStorage
```

### 3. Sistema de Pontuação

```typescript
// Cálculo de XP por lição
const calculateLessonXP = (progress: LessonProgress) => {
  let totalXP = 0;
  
  // Vocabulário (5 itens × 5 XP)
  totalXP += 25;
  
  // Frases (3 itens × 5 XP)
  totalXP += 15;
  
  // Listening (correto: 20 XP, errado: 5 XP)
  totalXP += progress.listeningCorrect ? 20 : 5;
  
  // Speaking (correto: 30 XP, errado: 5 XP)
  totalXP += progress.speakingCorrect ? 30 : 5;
  
  // Quiz (2 questões × 15 XP)
  totalXP += progress.quizScore * 15;
  
  // Bônus de conclusão
  totalXP += 50;
  
  return totalXP;
};
```

## Serviços

### contentService.ts

Responsável por carregar e gerenciar o conteúdo das lições.

**Métodos principais:**
- `getAllContent()`: Retorna todo o conteúdo
- `getLevelContent(level)`: Retorna conteúdo de um nível específico
- `getLesson(level, lessonId)`: Retorna uma lição específica
- `getAllLessons()`: Retorna todas as lições de todos os níveis

### ttsService.ts

Gerencia Text-to-Speech usando `expo-speech`.

**Métodos principais:**
- `speak(text, options)`: Fala um texto em inglês
- `stop()`: Para a reprodução
- `isSpeaking()`: Verifica se está falando
- `setDefaultSpeed(speed)`: Define velocidade padrão
- `setDefaultVolume(volume)`: Define volume padrão

### sttService.ts

Gerencia Speech-to-Text e gravação de áudio.

**Métodos principais:**
- `requestPermissions()`: Solicita permissão do microfone
- `startRecording()`: Inicia gravação
- `stopRecording()`: Para gravação e retorna URI
- `compareTranscription(expected, transcribed)`: Compara similaridade
- `mockTranscribe(audioUri, expectedText)`: Transcrição mock para MVP

**Nota:** Para produção, integrar com Google Cloud Speech API ou similar.

### storageService.ts

Wrapper para AsyncStorage com métodos específicos.

**Métodos principais:**
- `getUserProgress()`: Carrega progresso do usuário
- `saveUserProgress(progress)`: Salva progresso
- `initializeUserProgress()`: Inicializa progresso vazio
- `getSettings()`: Carrega configurações
- `saveSettings(settings)`: Salva configurações
- `resetProgress()`: Reseta todo o progresso

### gamificationService.ts

Gerencia lógica de gamificação.

**Métodos principais:**
- `calculateLessonXP(progress)`: Calcula XP de uma lição
- `updateStreak(progress)`: Atualiza streak diário
- `checkAchievements(progress)`: Verifica novas conquistas
- `isLevelUnlocked(level, progress)`: Verifica se nível está desbloqueado
- `getLevelProgress(level, progress)`: Retorna % de progresso de um nível

## Estado Global (Zustand)

### userStore.ts

Gerencia o progresso do usuário.

**Estado:**
```typescript
{
  progress: UserProgress | null,
  isLoading: boolean,
  error: string | null
}
```

**Ações:**
- `loadProgress()`: Carrega progresso do storage
- `updateLessonProgress(lessonProgress)`: Atualiza progresso de uma lição
- `addXP(amount)`: Adiciona XP
- `resetUserProgress()`: Reseta progresso
- `refreshProgress()`: Recarrega progresso

### settingsStore.ts

Gerencia configurações do app.

**Estado:**
```typescript
{
  settings: Settings | null,
  isLoading: boolean
}
```

**Ações:**
- `loadSettings()`: Carrega configurações
- `updateSettings(newSettings)`: Atualiza configurações
- `setLanguage(language)`: Define idioma
- `setTTSSpeed(speed)`: Define velocidade do TTS
- `setVolume(volume)`: Define volume

## Componentes

### VocabularySection

Exibe vocabulário com áudio TTS.

**Props:**
- `vocabulary: VocabularyItem[]`
- `onComplete: () => void`

**Funcionalidades:**
- Navegação entre palavras
- Botão de áudio para cada palavra
- Indicador de progresso (dots)

### PhrasesSection

Exibe frases modelo com áudio.

**Props:**
- `phrases: Phrase[]`
- `onComplete: () => void`

**Funcionalidades:**
- Navegação entre frases
- Áudio TTS para cada frase
- Tradução em português

### ListeningExercise

Exercício de escuta com transcrição.

**Props:**
- `text: string`
- `onComplete: (correct: boolean) => void`

**Funcionalidades:**
- Reprodução de áudio TTS
- Input para transcrição do usuário
- Comparação de similaridade
- Feedback de acerto/erro

### SpeakingExercise

Exercício de pronúncia com gravação.

**Props:**
- `prompt: string`
- `expected: string`
- `onComplete: (similarity: number) => void`

**Funcionalidades:**
- Botão de exemplo (TTS)
- Gravação de áudio
- Transcrição mock (MVP)
- Comparação de similaridade
- Feedback de pronúncia

### QuizSection

Quiz de múltipla escolha.

**Props:**
- `questions: QuizQuestion[]`
- `onComplete: (score: number, total: number) => void`

**Funcionalidades:**
- Navegação entre questões
- Seleção de resposta
- Feedback visual (correto/incorreto)
- Pontuação acumulada

### LessonSummary

Resumo final da lição.

**Props:**
- `lessonTitle: string`
- `score: number`
- `onFinish: () => void`

**Funcionalidades:**
- Exibição de pontuação
- XP ganho
- Mensagem motivacional
- Botão para voltar

## Adicionando Novo Conteúdo

### 1. Adicionar Nova Lição

Edite o arquivo JSON correspondente (`basic.json`, `intermediate.json`, ou `advanced.json`):

```json
{
  "id": 11,
  "title": "Nova Lição",
  "vocabulary": [
    { "en": "word", "pt": "palavra" }
  ],
  "phrases": [
    { "en": "Example phrase", "pt": "Frase exemplo" }
  ],
  "listening": {
    "text": "Listen to this sentence."
  },
  "speaking": {
    "prompt": "Say: Hello world",
    "expected": "Hello world"
  },
  "quiz": [
    {
      "question": "What is the translation?",
      "options": ["Option 1", "Option 2", "Option 3"],
      "answer": "Option 1"
    }
  ]
}
```

### 2. Adicionar Nova Conquista

Edite `constants/gamification.ts`:

```typescript
{
  id: 'new_achievement',
  title: 'Título da Conquista',
  description: 'Descrição da conquista',
  icon: '🏅',
  condition: (progress: UserProgress) => {
    // Lógica de desbloqueio
    return progress.totalXP >= 1000;
  },
}
```

## Testes

### Testar Localmente

```bash
# Iniciar servidor de desenvolvimento
npm start

# Executar no Android
npm run android

# Limpar cache
npm start -- --clear
```

### Testar Funcionalidades

1. **Vocabulário e Frases**: Verificar áudio TTS
2. **Listening**: Testar transcrição e comparação
3. **Speaking**: Testar gravação e permissões
4. **Quiz**: Verificar lógica de pontuação
5. **Progresso**: Verificar salvamento no AsyncStorage
6. **Streak**: Testar atualização diária
7. **Conquistas**: Verificar desbloqueio

### Debug

```typescript
// Adicionar logs em serviços
console.log('[ContentService] Loading lesson:', lessonId);

// Verificar AsyncStorage
import AsyncStorage from '@react-native-async-storage/async-storage';

const checkStorage = async () => {
  const keys = await AsyncStorage.getAllKeys();
  console.log('Storage keys:', keys);
  
  const progress = await AsyncStorage.getItem('@ingles_diario:user_progress');
  console.log('User progress:', JSON.parse(progress));
};
```

## Performance

### Otimizações Implementadas

1. **Lazy Loading**: Componentes carregados sob demanda
2. **Memoization**: Uso de `useMemo` e `useCallback` onde necessário
3. **AsyncStorage**: Operações assíncronas não bloqueantes
4. **TTS Cache**: Vozes carregadas uma vez

### Melhorias Futuras

1. Implementar cache de áudio TTS
2. Otimizar imagens e assets
3. Implementar paginação em listas longas
4. Adicionar loading states mais granulares

## Publicação

### Preparar para Produção

1. Atualizar versão em `app.json` e `package.json`
2. Testar em dispositivos reais
3. Verificar permissões
4. Testar modo offline
5. Verificar assets e ícones

### Build e Deploy

```bash
# Build para preview (APK)
npm run build:preview

# Build para produção (AAB)
npm run build:android

# Após build, fazer upload na Play Store Console
```

### Checklist de Publicação

- [ ] Versão atualizada
- [ ] Ícones e splash screen configurados
- [ ] Permissões corretas no `app.json`
- [ ] Testado em Android 8+
- [ ] Screenshots para Play Store
- [ ] Descrição e textos promocionais
- [ ] Política de privacidade (se necessário)

## Troubleshooting

### Problemas Comuns

**Expo Router não funciona:**
- Verificar `main` em `package.json`: `"expo-router/entry"`
- Verificar estrutura de pastas em `app/`

**TTS não funciona:**
- Verificar permissões
- Testar em dispositivo real (não funciona bem em alguns emuladores)

**AsyncStorage não persiste:**
- Verificar se o app não está sendo limpo pelo sistema
- Testar em dispositivo real

**Build falha:**
- Verificar `eas.json`
- Verificar credenciais Expo
- Checar logs de erro do EAS Build

## Recursos Úteis

- [Expo Documentation](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/)
- [Expo Router Documentation](https://expo.github.io/router/docs/)
- [Zustand Documentation](https://github.com/pmndrs/zustand)
- [EAS Build Documentation](https://docs.expo.dev/build/introduction/)

---

**Happy Coding! 🚀**
