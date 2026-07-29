# Correção v5.1: provas de 2009 a 2025

Este patch mantém 2024 e 2025 locais e restaura 2009 a 2023 pela API enem.dev.

## Uso

1. Copie `aplicar-correcao-v5.1.cjs` para a raiz do projeto, ao lado de `App.tsx`.
2. Pare o Expo com Ctrl+C.
3. Execute:

```powershell
node .\aplicar-correcao-v5.1.cjs
npx tsc --noEmit
npx expo start --clear
```

O script cria `App.tsx.bak-v5` antes da alteração.
