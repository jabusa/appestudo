# Guia de Build para Google Play Store

## 📋 Informações do Build

### Configurações do App

| Propriedade | Valor |
|------------|-------|
| **Nome de Exibição** | Inglês Diário |
| **Package ID** | `com.inglesdiario.app` |
| **Version Name** | `1.0.0` |
| **Version Code** | `1` |
| **Min SDK** | 24 (Android 7.0) |
| **Target SDK** | 34 (Android 14) |
| **Compile SDK** | 34 |

### ABIs Suportadas

✅ **arm64-v8a** (64-bit) - Obrigatório para Play Store  
✅ **armeabi-v7a** (32-bit) - Compatibilidade com dispositivos antigos

### Otimizações

✅ **ProGuard/R8** - Minificação e ofuscação habilitadas  
✅ **Shrink Resources** - Remoção de recursos não utilizados  
✅ **Mapping File** - Gerado para debug de crashes

---

## 🚀 Método 1: Build com EAS (Recomendado)

### Pré-requisitos

1. **Conta Expo** (gratuita)
   - Crie em: https://expo.dev/signup

2. **EAS CLI instalado**
   ```bash
   npm install -g eas-cli
   ```

3. **Login no EAS**
   ```bash
   eas login
   ```

### Passo a Passo

#### 1. Configurar Projeto

```bash
cd ingles-diario
eas build:configure
```

Quando perguntado:
- **Generate a new Android Keystore?** → Yes
- **Would you like to set up Push Notifications?** → No (por enquanto)

#### 2. Gerar AAB (App Bundle) para Play Store

```bash
eas build --platform android --profile production
```

Isso irá:
- ✅ Criar e gerenciar keystore automaticamente
- ✅ Gerar arquivo `.aab` assinado
- ✅ Aplicar minificação e otimizações
- ✅ Incluir ABIs arm64-v8a e armeabi-v7a
- ✅ Gerar mapping.txt para ProGuard

**Tempo estimado**: 10-20 minutos

#### 3. Gerar APK Universal para Testes

```bash
eas build --platform android --profile production-apk
```

Isso gera um APK universal que pode ser instalado diretamente em qualquer dispositivo Android.

#### 4. Baixar os Builds

Após o build completar:

```bash
# Listar builds
eas build:list

# Baixar último build
eas build:download --platform android --latest
```

Ou acesse o painel web: https://expo.dev/accounts/[seu-usuario]/projects/ingles-diario/builds

---

## 🔧 Método 2: Build Local (Avançado)

### Pré-requisitos

- **Android Studio** instalado
- **JDK 17** ou superior
- **Android SDK** (API 34)
- **Gradle** configurado

### Passo 1: Pré-build do Expo

```bash
cd ingles-diario
npx expo prebuild --platform android --clean
```

Isso gera a pasta `android/` com código nativo.

### Passo 2: Gerar Keystore

```bash
keytool -genkeypair -v \
  -storetype PKCS12 \
  -keystore ingles-diario-release.keystore \
  -alias ingles-diario-key \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -storepass SUA_SENHA_AQUI \
  -keypass SUA_SENHA_AQUI \
  -dname "CN=Inglês Diário, OU=Mobile, O=Sua Empresa, L=Sua Cidade, ST=Seu Estado, C=BR"
```

**⚠️ IMPORTANTE**: Guarde este arquivo `.keystore` e as senhas em local seguro!

### Passo 3: Configurar Assinatura

Crie o arquivo `android/gradle.properties`:

```properties
MYAPP_UPLOAD_STORE_FILE=ingles-diario-release.keystore
MYAPP_UPLOAD_KEY_ALIAS=ingles-diario-key
MYAPP_UPLOAD_STORE_PASSWORD=SUA_SENHA_AQUI
MYAPP_UPLOAD_KEY_PASSWORD=SUA_SENHA_AQUI
```

Edite `android/app/build.gradle`:

```gradle
android {
    ...
    signingConfigs {
        release {
            if (project.hasProperty('MYAPP_UPLOAD_STORE_FILE')) {
                storeFile file(MYAPP_UPLOAD_STORE_FILE)
                storePassword MYAPP_UPLOAD_STORE_PASSWORD
                keyAlias MYAPP_UPLOAD_KEY_ALIAS
                keyPassword MYAPP_UPLOAD_KEY_PASSWORD
            }
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

### Passo 4: Build AAB

```bash
cd android
./gradlew bundleRelease
```

**Saída**: `android/app/build/outputs/bundle/release/app-release.aab`

### Passo 5: Build APK Universal

```bash
cd android
./gradlew assembleRelease
```

**Saída**: `android/app/build/outputs/apk/release/app-release.apk`

### Passo 6: Coletar Mapping File

```bash
cp android/app/build/outputs/mapping/release/mapping.txt ./proguard-mapping-v1.0.0.txt
```

---

## 📦 Entregáveis

Após o build, você terá:

### 1. **app-release.aab** (Para Play Store)
- Arquivo otimizado para publicação
- Tamanho: ~15-25 MB (estimado)
- Formato: Android App Bundle
- **Use este para upload na Play Console**

### 2. **app-release.apk** (Para Testes)
- APK universal para instalação direta
- Tamanho: ~30-50 MB (estimado)
- Funciona em todos os dispositivos
- **Use este para testar antes de publicar**

### 3. **mapping.txt** (ProGuard)
- Necessário para desobfuscar stack traces
- **Guarde este arquivo para cada versão**
- Upload na Play Console em "Versões" → "Desobfuscação"

### 4. **ingles-diario-release.keystore** (Keystore)
- Chave de assinatura do app
- **CRÍTICO**: Guarde em local seguro
- **Sem este arquivo, você não pode atualizar o app**
- Alias: `ingles-diario-key`

---

## 🔐 Segurança do Keystore

### ⚠️ MUITO IMPORTANTE

O arquivo `.keystore` é a **identidade única** do seu app:

- ✅ Faça backup em múltiplos locais seguros
- ✅ Use senha forte (mínimo 12 caracteres)
- ✅ Nunca compartilhe publicamente
- ✅ Não commite no Git
- ❌ Se perder, **não poderá atualizar o app na Play Store**

### Recomendações de Backup

1. **Google Drive** (pasta privada)
2. **Gerenciador de senhas** (1Password, Bitwarden)
3. **Backup local criptografado**
4. **Play App Signing** (Google gerencia a chave)

---

## 📤 Upload na Google Play Console

### 1. Acessar Play Console

https://play.google.com/console/

### 2. Criar Novo App

1. Clique em **"Criar app"**
2. Preencha:
   - Nome: **Inglês Diário**
   - Idioma padrão: **Português (Brasil)**
   - Tipo: **App**
   - Gratuito/Pago: **Gratuito**

### 3. Preencher Informações Obrigatórias

#### Ficha da Loja
- **Descrição curta** (80 caracteres)
- **Descrição completa** (4000 caracteres)
- **Ícone** (512x512 px)
- **Imagem de destaque** (1024x500 px)
- **Screenshots** (mínimo 2, máximo 8)
  - Telefone: 16:9 ou 9:16
  - Tablet (opcional): 16:9 ou 9:16

#### Categorização
- **Categoria**: Educação
- **Subcategoria**: Idiomas
- **Tags**: inglês, educação, gamificação, vocabulário

#### Classificação de Conteúdo
- Preencher questionário
- Provavelmente: **LIVRE** (sem violência, drogas, etc.)

#### Público-alvo
- **Faixa etária**: 13+ ou Todos
- **Crianças**: Não é direcionado a crianças

### 4. Upload do AAB

1. Vá em **"Versões"** → **"Produção"**
2. Clique em **"Criar nova versão"**
3. Faça upload do arquivo `.aab`
4. Preencha:
   - **Nome da versão**: 1.0.0
   - **Notas da versão** (o que há de novo)

### 5. Upload do Mapping File

1. Na mesma tela de versão
2. Seção **"Desobfuscação"**
3. Upload do `mapping.txt`

### 6. Revisar e Publicar

1. Clique em **"Revisar versão"**
2. Corrija quaisquer avisos
3. Clique em **"Iniciar lançamento para produção"**

### 7. Aguardar Aprovação

- **Primeira versão**: 1-7 dias
- **Atualizações**: Algumas horas a 2 dias

---

## 🧪 Testar Antes de Publicar

### Opção 1: Teste Interno (Recomendado)

1. Na Play Console, vá em **"Versões"** → **"Teste interno"**
2. Crie uma faixa de teste
3. Adicione emails de testadores
4. Faça upload do `.aab`
5. Testadores recebem link para instalar

### Opção 2: APK Local

```bash
# Instalar APK no dispositivo conectado via USB
adb install app-release.apk

# Ou envie o APK para o celular e instale manualmente
```

---

## ✅ Checklist de Publicação

### Antes do Build
- [ ] Versão atualizada em `app.json`
- [ ] Ícone e splash configurados
- [ ] Permissões revisadas (apenas necessárias)
- [ ] AdMob desabilitado (`ADS_ENABLED = false`)
- [ ] App testado em desenvolvimento
- [ ] Conteúdo das lições revisado

### Durante o Build
- [ ] Build AAB gerado com sucesso
- [ ] Build APK gerado para testes
- [ ] Mapping.txt salvo
- [ ] Keystore salvo em local seguro

### Antes de Publicar
- [ ] APK testado em dispositivo real
- [ ] Todas as funcionalidades funcionando
- [ ] Sem crashes ou bugs críticos
- [ ] Screenshots capturados (mínimo 2)
- [ ] Descrição da loja escrita
- [ ] Ícone 512x512 preparado

### Na Play Console
- [ ] App criado
- [ ] Ficha da loja preenchida
- [ ] Classificação de conteúdo completa
- [ ] AAB enviado
- [ ] Mapping.txt enviado
- [ ] Notas da versão escritas
- [ ] Versão revisada
- [ ] Publicação iniciada

---

## 📊 Relatório de Build

### Configurações Aplicadas

```
Application ID:    com.inglesdiario.app
Version Name:      1.0.0
Version Code:      1

Min SDK Version:   24 (Android 7.0 Nougat)
Target SDK:        34 (Android 14)
Compile SDK:       34

ABIs Incluídas:    arm64-v8a, armeabi-v7a
Build Type:        Release
Minify Enabled:    true
Shrink Resources:  true
ProGuard:          Enabled (R8)

Permissões:
  - RECORD_AUDIO (microfone para exercícios de fala)
  - INTERNET (futuro AdMob e atualizações)
  - ACCESS_NETWORK_STATE (verificar conectividade)
```

### Tamanhos Estimados

| Arquivo | Tamanho Estimado |
|---------|------------------|
| AAB (App Bundle) | 15-25 MB |
| APK Universal | 30-50 MB |
| APK arm64-v8a | 15-25 MB |
| APK armeabi-v7a | 15-25 MB |

**Nota**: Tamanhos reais podem variar. O Play Store otimiza e entrega apenas o APK específico para cada dispositivo.

---

## 🐛 Troubleshooting

### Erro: "Duplicate class found"

```bash
cd android
./gradlew clean
cd ..
npx expo prebuild --clean
```

### Erro: "SDK not found"

Configure `ANDROID_HOME`:

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

### Erro: "Keystore not found"

Certifique-se de que o arquivo `.keystore` está no diretório `android/app/`.

### Build muito lento

Use cache do Gradle:

```bash
cd android
./gradlew assembleRelease --build-cache
```

---

## 📚 Recursos Úteis

- **Expo Build Documentation**: https://docs.expo.dev/build/introduction/
- **Play Console Help**: https://support.google.com/googleplay/android-developer
- **Android App Bundle**: https://developer.android.com/guide/app-bundle
- **ProGuard/R8**: https://developer.android.com/build/shrink-code

---

## 🆘 Suporte

Se encontrar problemas:

1. **Logs do EAS Build**: `eas build:list` → Ver detalhes
2. **Logs do Gradle**: `cd android && ./gradlew bundleRelease --stacktrace`
3. **Documentação Expo**: https://docs.expo.dev/
4. **Comunidade Expo**: https://forums.expo.dev/

---

**Última atualização**: Versão 1.0.0 (MVP)
