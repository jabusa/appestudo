# Quick Start - Inglês Diário

## Instalação Rápida

### 1. Instalar Dependências

```bash
cd ingles-diario
npm install
```

### 2. Iniciar Servidor de Desenvolvimento

```bash
npm start
```

### 3. Executar no Android

**Opção A: Expo Go (Recomendado para teste rápido)**

1. Instale o app Expo Go no seu dispositivo Android
2. Escaneie o QR code exibido no terminal
3. O app será carregado automaticamente

**Opção B: Emulador Android**

```bash
npm run android
```

Certifique-se de ter o Android Studio instalado e um emulador configurado.

## Estrutura do Projeto

```
ingles-diario/
├── app/              # Telas (Expo Router)
├── components/       # Componentes React
├── services/         # Lógica de negócio
├── store/            # Estado global (Zustand)
├── content/          # Lições em JSON
├── constants/        # Configurações
├── types/            # TypeScript types
└── assets/           # Imagens e ícones
```

## Comandos Úteis

```bash
# Iniciar desenvolvimento
npm start

# Executar no Android
npm run android

# Limpar cache
npm start -- --clear

# Resetar projeto
npm run reset

# Build para produção
npm run build:android
```

## Primeiros Passos no App

1. **Home**: Veja seu progresso geral
2. **Lições**: Escolha uma lição para começar
3. **Exercícios**: Complete vocabulário, frases, listening, speaking e quiz
4. **Ranking**: Acompanhe suas estatísticas
5. **Configurações**: Ajuste TTS e volume

## Testando Funcionalidades

### Vocabulário e Frases
- Toque no ícone de áudio para ouvir a pronúncia
- Navegue entre os itens

### Listening
- Ouça o áudio quantas vezes precisar
- Digite o que você ouviu
- Receba feedback instantâneo

### Speaking
- Ouça o exemplo primeiro
- Grave sua pronúncia
- Receba análise de similaridade

### Quiz
- Responda as questões
- Veja feedback imediato
- Acumule pontos

## Problemas Comuns

**Erro ao instalar:**
```bash
rm -rf node_modules package-lock.json
npm install
```

**App não inicia:**
```bash
npm start -- --clear
```

**Permissão de microfone:**
- Vá em Configurações do Android
- Apps > Inglês Diário > Permissões
- Ative o microfone

## Próximos Passos

- Complete a primeira lição do nível Básico
- Mantenha um streak diário
- Desbloqueie todas as conquistas
- Complete os 3 níveis

## Suporte

Para mais detalhes, consulte:
- `README.md` - Documentação completa
- `DEVELOPMENT.md` - Guia de desenvolvimento

---

**Bom aprendizado! 🚀📚**
