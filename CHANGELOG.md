# Changelog - Inglês Diário

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.

## [1.0.0] - 2025-10-28

### ✨ Funcionalidades Iniciais

#### Aprendizado
- 3 níveis de dificuldade (Básico, Intermediário, Avançado)
- 30 lições totais (10 por nível)
- Sistema de desbloqueio progressivo (70% para avançar)

#### Exercícios Interativos
- **Vocabulário**: Aprenda palavras com áudio TTS
- **Frases**: Contextualize em frases reais
- **Listening**: Exercícios de escuta com transcrição
- **Speaking**: Grave e receba feedback de pronúncia
- **Quiz**: Questões de múltipla escolha

#### Gamificação
- Sistema de XP (pontos de experiência)
- Streak diário (sequência de dias estudando)
- 6 conquistas desbloqueáveis
- Ranking local com estatísticas

#### Interface
- 4 telas principais (Home, Lições, Ranking, Configurações)
- Design moderno com Material Design
- Navegação por tabs
- Indicadores de progresso visuais

#### Recursos Técnicos
- Text-to-Speech nativo (expo-speech)
- Speech-to-Text com gravação de áudio
- Armazenamento local (AsyncStorage)
- Modo offline completo
- Suporte a Android 8+

#### Configurações
- Ajuste de velocidade do TTS (0.75x, 1x, 1.25x)
- Controle de volume
- Opção de resetar progresso

### 🏗️ Arquitetura

#### Stack Tecnológico
- React Native 0.81
- Expo ~54.0
- TypeScript 5.9
- Expo Router 6.0 (file-based routing)
- Zustand 5.0 (estado global)
- AsyncStorage 2.2 (persistência)

#### Estrutura
- Arquitetura modular com separação clara de responsabilidades
- Serviços dedicados (TTS, STT, Storage, Gamification)
- Componentes reutilizáveis
- Estado global gerenciado com Zustand
- Types TypeScript completos

### 📦 Conteúdo

#### Nível Básico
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

#### Nível Intermediário
1. Daily Routine (Present Simple)
2. Past Simple (regular verbs)
3. Future with "will" and "going to"
4. Comparatives and Superlatives
5. Present Perfect
6. Modal Verbs
7. Prepositions
8. Questions
9. Countable/Uncountable Nouns
10. Giving Directions

#### Nível Avançado
1. Conditionals
2. Phrasal Verbs 1
3. Phrasal Verbs 2
4. Passive Voice
5. Reported Speech
6. Relative Clauses
7. Business Vocabulary
8. Idioms and Expressions
9. Formal vs Informal
10. Complex Sentences

### 🎮 Sistema de Pontuação

#### XP por Atividade
- Vocabulário: 5 XP por item
- Frases: 5 XP por item
- Listening (correto): 20 XP
- Listening (errado): 5 XP
- Speaking (correto): 30 XP
- Speaking (errado): 5 XP
- Quiz: 15 XP por questão correta
- Bônus de conclusão: 50 XP

#### Conquistas
- 🎯 Primeiro Passo: Complete a primeira lição
- 🔥 Semana Forte: 7 dias de streak
- ⭐ Mestre do Básico: Complete o nível Básico
- 🌍 Poliglota: Complete todas as 30 lições
- 💯 Perfeccionista: 100% em 5 lições
- 🏃 Maratonista: 5 lições em um dia

### 📱 Build e Deploy

- Configuração EAS Build
- Suporte para APK (preview) e AAB (produção)
- Package: com.inglesdiario.app
- Target SDK: 34 (Android 14)
- Min SDK: 24 (Android 7.0)

### 📝 Documentação

- README.md completo
- DEVELOPMENT.md com guia técnico
- QUICKSTART.md para início rápido
- Comentários inline no código
- Types TypeScript documentados

### 🔧 Melhorias Futuras (Roadmap)

#### Fase 2
- [ ] Integração com Google Cloud Speech API
- [ ] Backend com Firebase
- [ ] Ranking global entre usuários
- [ ] Sistema de amigos
- [ ] Notificações push para lembrete de estudo

#### Fase 3
- [ ] Mais níveis e conteúdo
- [ ] Exercícios de escrita
- [ ] Sistema de revisão espaçada
- [ ] Certificados de conclusão
- [ ] Modo de prática livre

#### Fase 4
- [ ] Suporte para iOS
- [ ] Progressive Web App (PWA)
- [ ] Modo dark
- [ ] Temas customizáveis
- [ ] Acessibilidade aprimorada

### 🐛 Problemas Conhecidos

#### MVP Limitations
- Speech-to-Text usa transcrição mock (não integrado com API real)
- Sem backend (dados apenas locais)
- Sem ranking global
- Apenas Android (iOS não implementado)

#### Workarounds
- Para produção, integrar Google Cloud Speech API
- Para ranking global, implementar Firebase/Firestore
- Para iOS, configurar build com EAS

---

## Como Contribuir

Para sugerir melhorias ou reportar bugs:
1. Abra uma issue no repositório
2. Descreva o problema ou sugestão
3. Inclua screenshots se aplicável
4. Aguarde feedback da equipe

---

**Versão atual: 1.0.0 (MVP)**
