# Guia de Ativação do Google AdMob

## Status Atual

✅ **SDK do AdMob instalado e configurado**  
✅ **Funções de monetização prontas**  
❌ **Anúncios DESABILITADOS** (não serão exibidos)

O aplicativo está preparado para monetização, mas os anúncios não serão exibidos até você ativar manualmente após a publicação na Play Store.

---

## Passo a Passo para Ativar Anúncios

### 1. Criar Conta no Google AdMob

1. Acesse [https://admob.google.com/](https://admob.google.com/)
2. Faça login com sua conta Google
3. Clique em "Começar" e siga o processo de cadastro
4. Aceite os termos de serviço

### 2. Registrar o Aplicativo no AdMob

1. No painel do AdMob, clique em **"Apps"** → **"Adicionar app"**
2. Selecione **"Android"** como plataforma
3. Informe que o app **já está publicado na Play Store**
4. Cole o link da Play Store do seu app
5. Clique em **"Adicionar"**

O AdMob irá gerar um **App ID** no formato:
```
ca-app-pub-1234567890123456~1234567890
```

### 3. Criar Blocos de Anúncios (Ad Units)

Você precisa criar 3 tipos de blocos de anúncios:

#### 3.1. Banner (para tela inicial)
1. Vá em **"Apps"** → Selecione seu app → **"Blocos de anúncios"**
2. Clique em **"Adicionar bloco de anúncios"**
3. Selecione **"Banner"**
4. Nome: `Banner Home`
5. Clique em **"Criar bloco de anúncios"**
6. Copie o **Ad Unit ID** gerado (formato: `ca-app-pub-XXXX/YYYY`)

#### 3.2. Intersticial (entre lições)
1. Clique em **"Adicionar bloco de anúncios"**
2. Selecione **"Intersticial"**
3. Nome: `Intersticial Lições`
4. Clique em **"Criar bloco de anúncios"**
5. Copie o **Ad Unit ID**

#### 3.3. Recompensado (para bônus)
1. Clique em **"Adicionar bloco de anúncios"**
2. Selecione **"Recompensado"**
3. Nome: `Recompensado Bônus`
4. Clique em **"Criar bloco de anúncios"**
5. Copie o **Ad Unit ID**

### 4. Configurar os IDs no Código

#### 4.1. Editar `app.json`

Abra o arquivo `/app.json` e substitua os IDs de exemplo:

```json
{
  "plugins": [
    [
      "react-native-google-mobile-ads",
      {
        "androidAppId": "SEU_APP_ID_AQUI",  // ← Cole seu App ID aqui
        "iosAppId": "ca-app-pub-XXXXXXXXXXXXXXXX~XXXXXXXXXX"
      }
    ]
  ]
}
```

**Exemplo:**
```json
"androidAppId": "ca-app-pub-1234567890123456~1234567890"
```

#### 4.2. Editar `services/adMobService.ts`

Abra o arquivo `/services/adMobService.ts` e edite a seção de configuração:

```typescript
// ========================================
// CONFIGURAÇÃO - EDITE AQUI APÓS PUBLICAR
// ========================================

/**
 * Habilitar/Desabilitar anúncios
 * Mude para true quando quiser ativar os anúncios
 */
export const ADS_ENABLED = true;  // ← Mude de false para true

/**
 * IDs do AdMob
 */
export const ADMOB_CONFIG = {
  APP_ID: 'ca-app-pub-1234567890123456~1234567890',  // ← Seu App ID
  
  BANNER_AD_UNIT: __DEV__ 
    ? TestIds.BANNER 
    : 'ca-app-pub-1234567890123456/1111111111',  // ← Seu Banner Ad Unit ID
    
  INTERSTITIAL_AD_UNIT: __DEV__ 
    ? TestIds.INTERSTITIAL 
    : 'ca-app-pub-1234567890123456/2222222222',  // ← Seu Intersticial Ad Unit ID
    
  REWARDED_AD_UNIT: __DEV__ 
    ? TestIds.REWARDED 
    : 'ca-app-pub-1234567890123456/3333333333',  // ← Seu Rewarded Ad Unit ID
};
```

### 5. Personalizar Configurações de Exibição (Opcional)

No mesmo arquivo `adMobService.ts`, você pode ajustar quando os anúncios aparecem:

```typescript
export const AD_DISPLAY_CONFIG = {
  // Mostrar banner na home?
  SHOW_BANNER_HOME: true,
  
  // Mostrar intersticial após completar lição?
  SHOW_INTERSTITIAL_AFTER_LESSON: true,
  
  // Mostrar intersticial a cada X lições completadas
  INTERSTITIAL_FREQUENCY: 3,  // ← Ajuste a frequência (ex: 3, 5, 10)
  
  // Mostrar rewarded ad para desbloquear dicas?
  SHOW_REWARDED_FOR_HINTS: true,
};
```

### 6. Gerar Novo Build

Após editar os arquivos, você precisa gerar um novo build:

```bash
# Gerar AAB para Play Store
npm run build:android
```

ou

```bash
eas build --platform android --profile production
```

### 7. Fazer Upload na Play Store

1. Acesse o [Google Play Console](https://play.google.com/console/)
2. Selecione seu app
3. Vá em **"Versões"** → **"Produção"**
4. Clique em **"Criar nova versão"**
5. Faça upload do arquivo `.aab` gerado
6. Preencha as informações de versão
7. Clique em **"Revisar versão"** → **"Iniciar lançamento"**

### 8. Aguardar Aprovação

- O Google Play pode levar de **algumas horas a alguns dias** para aprovar a atualização
- Os anúncios do AdMob podem levar **até 24 horas** para começar a aparecer após a aprovação

---

## Tipos de Anúncios Implementados

### 🎯 Banner
- **Onde aparece**: Parte inferior da tela inicial
- **Quando aparece**: Sempre visível na home (se habilitado)
- **Receita**: Baixa, mas constante

### 📺 Intersticial (Tela Cheia)
- **Onde aparece**: Entre telas, após completar lições
- **Quando aparece**: A cada 3 lições completadas (configurável)
- **Receita**: Média a alta

### 🎁 Recompensado
- **Onde aparece**: Quando usuário quer bônus/dicas
- **Quando aparece**: Usuário escolhe assistir para ganhar recompensa
- **Receita**: Alta (melhor engajamento)

---

## Testando Anúncios em Desenvolvimento

Durante o desenvolvimento (`__DEV__ = true`), o app usa **Test IDs** automaticamente, então você pode testar sem ganhar receita real.

Para testar com IDs reais em produção:
1. Adicione seu dispositivo como **dispositivo de teste** no AdMob
2. Vá em **"Configurações"** → **"Dispositivos de teste"**
3. Adicione o ID do seu dispositivo Android

---

## Checklist de Ativação

- [ ] Criar conta no Google AdMob
- [ ] Registrar app no AdMob
- [ ] Criar bloco de anúncios Banner
- [ ] Criar bloco de anúncios Intersticial
- [ ] Criar bloco de anúncios Recompensado
- [ ] Copiar App ID e Ad Unit IDs
- [ ] Editar `app.json` com App ID
- [ ] Editar `services/adMobService.ts` com todos os IDs
- [ ] Mudar `ADS_ENABLED` para `true`
- [ ] Gerar novo build (AAB)
- [ ] Fazer upload na Play Store
- [ ] Aguardar aprovação
- [ ] Verificar se anúncios estão aparecendo

---

## Receita Estimada

A receita do AdMob varia muito, mas aqui está uma estimativa conservadora:

| Métrica | Valor Estimado |
|---------|----------------|
| eCPM (custo por mil impressões) | $0.50 - $3.00 |
| CTR (taxa de cliques) | 1% - 5% |
| Receita por usuário ativo/mês | $0.10 - $1.00 |

**Exemplo:**
- 1.000 usuários ativos/mês
- Cada usuário completa 10 lições/mês
- 3.333 impressões de intersticial
- eCPM de $1.50
- **Receita mensal: ~$5.00**

Com 10.000 usuários: **~$50/mês**  
Com 100.000 usuários: **~$500/mês**

---

## Suporte

- **Documentação oficial**: [https://developers.google.com/admob](https://developers.google.com/admob)
- **Central de ajuda**: [https://support.google.com/admob](https://support.google.com/admob)
- **Políticas do AdMob**: [https://support.google.com/admob/answer/6128543](https://support.google.com/admob/answer/6128543)

---

## Importante

⚠️ **Não clique nos próprios anúncios!** Isso pode resultar em banimento da conta AdMob.

⚠️ **Respeite as políticas do AdMob** sobre conteúdo e comportamento do app.

⚠️ **Não force cliques** ou use técnicas enganosas para aumentar receita.

---

**Última atualização**: Versão 1.0.0 (MVP)
