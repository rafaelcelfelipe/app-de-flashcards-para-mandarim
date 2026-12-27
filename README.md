# App de flashcards para mandarim

Um app de flashcards para aprender mandarim. É uma página estática (`index.html` + `vendor/firebase.js`), hospedada de graça na Vercel, com os dados no Firebase.

- **Repetição espaçada no estilo Anki (SM-2):** você avalia cada card com Errei, Difícil, Bom ou Fácil, e o app agenda a próxima revisão. Card errado vai para o fim da fila do dia; card acertado só volta no dia da revisão.
- **Cada palavra vira dois cards:** Mandarim → PT e PT → Mandarim. Os dois lados da mesma palavra não aparecem no mesmo dia.
- **Hanzi opcional:** dá para estudar só o pinyin e a pronúncia. Digite o pinyin com números (`ni3 hao3` → `nǐ hǎo`).
- **Legenda dos tons**, adição em lote (colando de uma planilha) e uma tela com o status e a próxima revisão de cada card.
- **Aba de estatísticas:** taxa de acerto, cards por dia (acertos e erros), sequência de dias, previsão de revisões, calendário de estudo, respostas por botão, acerto por lado, intervalos e palavras que você mais erra.
- **Dados no Firebase (Firestore)**, com login por e-mail e senha: sincroniza entre aparelhos e funciona sem internet usando uma cópia no navegador. Botão de copiar e restaurar o backup.

## Hospedagem e banco de dados (grátis)

- **Site:** Vercel (plano Hobby), importando este repositório. Não precisa de build: é só servir os arquivos.
- **Banco e login:** Firebase (plano Spark). A configuração do projeto está em `FIREBASE` no `index.html` (é pública; quem protege os dados são as regras abaixo).
- `vendor/firebase.js` é o SDK do Firebase 13.5.1 empacotado num arquivo só, para não depender de CDN.

Regras do Firestore (cada usuário só lê e grava os próprios dados):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

Estrutura: `users/<uid>/app/meta` (configurações e histórico) e `users/<uid>/notes/<id>` (cada palavra com seus 2 cards).
