# Versão Android e iOS (Capacitor)

O projeto atual já contém o aplicativo Android nativo (WebView) e a versão web instalável (PWA). Para gerar também os projetos nativos iOS/Android com Capacitor, em um computador com Node.js instalado: 

```bash
npm install
npx cap add android
npx cap add ios
npx cap sync
```

Abra `android/` no Android Studio para gerar APK/AAB. Para iOS é obrigatório usar macOS com Xcode; abra `ios/App/App.xcworkspace`, configure assinatura/certificado Apple e compile.

## Instalação sem loja
- Android: publique o conteúdo de `app/src/main/assets/` em um endereço HTTPS e abra no Chrome; menu ⋮ > Instalar app / Adicionar à tela inicial.
- iPhone/iPad: abra o mesmo endereço HTTPS no Safari; Compartilhar > Adicionar à Tela de Início.

Os registros são guardados localmente no aparelho/navegador. Não há sincronização automática entre aparelhos; exporte/copiei os relatórios para manter uma cópia.
