# Informações de Assinatura do App

## 🔐 Keystore e Assinatura

### Opção 1: Play App Signing (Recomendado)

Ao usar **EAS Build** com perfil de produção, o Expo/Google gerencia automaticamente a assinatura:

1. **EAS gera um keystore** na primeira build
2. **Google Play App Signing** gerencia a chave de upload
3. **Você não precisa** gerenciar manualmente o keystore
4. **Mais seguro** - Google mantém backup da chave

#### Como Funciona

```
Seu Build → EAS assina com chave de upload → Play Store re-assina com chave de produção
```

#### Vantagens

✅ Sem risco de perder a chave  
✅ Google gerencia backups  
✅ Pode resetar chave de upload se necessário  
✅ Mais simples para iniciantes

#### Configuração

Quando fizer o primeiro upload na Play Console:

1. Vá em **"Configurações"** → **"Integridade do app"**
2. Clique em **"Usar o Play App Signing"**
3. Escolha **"Permitir que o Google gere e gerencie minha chave de assinatura do app"**
4. Aceite os termos

**Pronto!** O Google cuida do resto.

---

### Opção 2: Keystore Manual (Avançado)

Se preferir gerenciar você mesmo:

#### Gerar Keystore

```bash
keytool -genkeypair -v \
  -storetype PKCS12 \
  -keystore ingles-diario-release.keystore \
  -alias ingles-diario-key \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -storepass [SENHA_FORTE_AQUI] \
  -keypass [SENHA_FORTE_AQUI] \
  -dname "CN=Inglês Diário, OU=Mobile, O=Sua Empresa, L=Sua Cidade, ST=Seu Estado, C=BR"
```

#### Informações do Keystore

| Campo | Valor |
|-------|-------|
| **Nome do arquivo** | `ingles-diario-release.keystore` |
| **Alias** | `ingles-diario-key` |
| **Algoritmo** | RSA 2048-bit |
| **Validade** | 10.000 dias (~27 anos) |
| **Tipo** | PKCS12 |

#### ⚠️ CRÍTICO: Backup do Keystore

**Sem o keystore, você NÃO PODE atualizar o app!**

Faça backup em:

1. ✅ **Google Drive** (pasta privada)
2. ✅ **Gerenciador de senhas** (1Password, Bitwarden, LastPass)
3. ✅ **HD externo** (criptografado)
4. ✅ **Serviço de backup em nuvem** (Dropbox, OneDrive)

**Nunca:**
- ❌ Commite no Git/GitHub
- ❌ Compartilhe publicamente
- ❌ Envie por email não criptografado
- ❌ Deixe apenas em um lugar

#### Configurar EAS para Usar Keystore Manual

Crie `credentials.json`:

```json
{
  "android": {
    "keystore": {
      "keystorePath": "./ingles-diario-release.keystore",
      "keystorePassword": "SUA_SENHA_AQUI",
      "keyAlias": "ingles-diario-key",
      "keyPassword": "SUA_SENHA_AQUI"
    }
  }
}
```

Build com keystore manual:

```bash
eas build --platform android --profile production --local-credentials
```

---

## 📋 Informações para Documentação

### Para Guardar com o Keystore

```
App Name: Inglês Diário
Package ID: com.inglesdiario.app
Keystore File: ingles-diario-release.keystore
Key Alias: ingles-diario-key
Store Password: [SENHA_DO_KEYSTORE]
Key Password: [SENHA_DA_CHAVE]

Gerado em: [DATA]
Validade: 10.000 dias
Algoritmo: RSA 2048-bit
Formato: PKCS12

IMPORTANTE: Sem este arquivo, não é possível atualizar o app na Play Store!
```

---

## 🔍 Verificar Informações do Keystore

### Ver detalhes do keystore

```bash
keytool -list -v -keystore ingles-diario-release.keystore
```

### Ver apenas o certificado SHA-1/SHA-256

```bash
keytool -list -v -keystore ingles-diario-release.keystore -alias ingles-diario-key
```

Você precisará do **SHA-1** e **SHA-256** para:
- Firebase (se adicionar no futuro)
- Google Sign-In (se adicionar no futuro)
- Facebook Login (se adicionar no futuro)

---

## 📤 Upload na Play Console

### Primeira Versão (com Play App Signing)

1. Acesse [Google Play Console](https://play.google.com/console/)
2. Selecione seu app
3. Vá em **"Versões"** → **"Produção"**
4. Clique em **"Criar nova versão"**
5. Faça upload do `.aab`
6. Na primeira vez, será perguntado sobre Play App Signing
7. Escolha **"Permitir que o Google gere e gerencie"**
8. Continue com a publicação

### Atualizações Futuras

1. Incremente `versionCode` e `versionName` em `app.json`
2. Gere novo build
3. Upload do novo `.aab`
4. Preencha notas da versão
5. Publique

---

## 🔄 Rotação de Chaves

### Quando Rotacionar

- ✅ Chave comprometida (vazou)
- ✅ Mudança de empresa/desenvolvedor
- ✅ Requisito de segurança

### Como Rotacionar (Play App Signing)

1. Vá em **"Configurações"** → **"Integridade do app"**
2. Clique em **"Chave de upload"**
3. Clique em **"Solicitar chave de upload"**
4. Siga as instruções do Google

**Nota**: Só é possível com Play App Signing ativado.

---

## 🆘 Perdi o Keystore, e agora?

### Com Play App Signing

✅ **Sem problemas!** O Google tem a chave principal.

Você pode:
1. Gerar nova chave de upload
2. Solicitar ao Google via Play Console
3. Continuar atualizando o app normalmente

### Sem Play App Signing

❌ **Problema grave!**

Você **NÃO PODE** atualizar o app. Opções:

1. **Publicar novo app** (novo package ID)
   - Perde todos os downloads e avaliações
   - Usuários precisam desinstalar e reinstalar

2. **Contatar Google Play Support**
   - Pode levar semanas
   - Não há garantia de recuperação

**Por isso Play App Signing é recomendado!**

---

## 📚 Recursos

- **Play App Signing**: https://support.google.com/googleplay/android-developer/answer/9842756
- **Keytool Documentation**: https://docs.oracle.com/javase/8/docs/technotes/tools/unix/keytool.html
- **EAS Build Credentials**: https://docs.expo.dev/app-signing/app-credentials/

---

## ✅ Checklist de Segurança

- [ ] Keystore gerado com senha forte
- [ ] Backup do keystore em 3+ locais
- [ ] Senhas armazenadas em gerenciador de senhas
- [ ] Keystore NÃO commitado no Git
- [ ] `.gitignore` inclui `*.keystore` e `credentials.json`
- [ ] Play App Signing ativado (recomendado)
- [ ] SHA-1 e SHA-256 documentados
- [ ] Informações do keystore guardadas com segurança

---

**Última atualização**: Versão 1.0.0 (MVP)
