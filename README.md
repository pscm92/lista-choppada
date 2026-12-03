# Lista da Choppada 🍺

App simples para organizar quem vai na choppada: convidados, agregados, quem bebe álcool e restrições alimentares, com um painel de indicadores (total de pessoas, litros de chopp, restrições por tipo, presença).

A lista é compartilhada em tempo real via Firebase Firestore e hospedada no GitHub Pages.

## Configuração (uma vez só)

1. **Firebase**
   - Crie um projeto em https://console.firebase.google.com (o plano gratuito basta).
   - Em *Build > Firestore Database*, crie o banco (modo produção, região `southamerica-east1`).
   - Na aba *Regras*, cole o conteúdo de [`firestore.rules`](firestore.rules) e publique.
   - Em *Configurações do projeto > Seus apps*, adicione um app **Web** e copie o objeto `firebaseConfig`.
2. **Configuração do app**: cole esses valores em [`firebase-config.js`](firebase-config.js).
3. **GitHub Pages**: *Settings > Pages > Build and deployment*, origem `Deploy from a branch`, branch `main`, pasta `/ (root)`.

O link fica em `https://<seu-usuario>.github.io/<nome-do-repo>/`.

## Observações

- Quem tiver o link consegue ver e editar a lista. Mande só para a galera da festa.
- Sem o Firebase configurado, o app abre em *modo de teste*: funciona, mas nada é salvo.
- Tudo está em um único `index.html`, sem build.
