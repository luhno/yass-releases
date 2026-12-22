# YASS na Google Play

O que preencher no Play Console, na ordem em que ele pergunta. Os textos ficam em [`metadata/android`](metadata/android), um arquivo por campo, na estrutura que o `fastlane supply` também lê.

## Criar o app

| Campo | Resposta |
|---|---|
| Nome do app | YASS: Simulador de Mercado |
| Idioma padrão | Português (Brasil), com ficha também em inglês (Estados Unidos) |
| Tipo | Jogo |
| Preço | Gratuito. Um app publicado como gratuito não pode virar pago depois |
| Pacote | `com.yass.supermarket`. Não muda depois do primeiro envio |

## Ficha da loja

| Campo | Limite | Português | Inglês |
|---|---|---|---|
| Título | 30 | [YASS: Simulador de Mercado](metadata/android/pt-BR/title.txt) | [YASS: Supermarket Simulator](metadata/android/en-US/title.txt) |
| Descrição curta | 80 | [arquivo](metadata/android/pt-BR/short_description.txt) | [arquivo](metadata/android/en-US/short_description.txt) |
| Descrição completa | 4000 | [arquivo](metadata/android/pt-BR/full_description.txt) | [arquivo](metadata/android/en-US/full_description.txt) |
| Novidades da versão | 500 | [arquivo](metadata/android/pt-BR/changelogs/default.txt) | [arquivo](metadata/android/en-US/changelogs/default.txt) |

**Imagens:** ícone de 512 × 512 px, imagem de destaque de 1024 × 500 px (sem transparência) e de 2 a 8 capturas de celular. Se alguma usa arte feita com IA, marque a declaração de conteúdo gerado por IA ao enviar.

**Categoria:** Simulação.

**Contato:** o e-mail é obrigatório e fica público na ficha. Vale criar um só para o jogo. A política de privacidade manda o jogador para ele.

## Conteúdo do app

Estas respostas valem para um build **sem anúncios e sem nada à venda**. Se isso mudar, refaça esta seção e a política de privacidade antes de enviar o build.

| Declaração | Resposta |
|---|---|
| Política de privacidade | `https://luhno.github.io/yass-releases/privacidade/` (fonte em [`docs/privacidade`](../docs/privacidade/index.html)). O link também precisa aparecer dentro do jogo |
| Acesso ao app | Todas as funções disponíveis, sem login |
| Anúncios | Não |
| ID de publicidade | Não. O manifesto do AAB não pode ter a permissão `AD_ID` |
| Segurança dos dados | Não coleta nem compartilha dados. O formulário é obrigatório mesmo assim |
| Público-alvo | 13 a 15, 16 a 17 e 18 ou mais |
| A ficha pode atrair crianças sem querer? (se o Console perguntar) | Sim. O visual é fofo e colorido, e o Google confere as imagens. Leia na tela o efeito da resposta: a ficha pode ganhar o selo "Não foi criado para crianças" |
| App de notícias, saúde, finanças ou governo | Não. O dinheiro e o banco são só do jogo |

### Classificação de conteúdo (questionário IARC)

Categoria: jogo.

| Pergunta sobre | Resposta |
|---|---|
| Violência, sangue ou medo | Não |
| Sexo ou nudez | Não |
| Linguagem ofensiva | Não |
| Álcool, tabaco ou drogas | Não. A loja vende só comida, bebida sem álcool e limpeza |
| Jogo de azar, real ou simulado | Não |
| Interação ou troca de conteúdo entre jogadores | Não |
| Compartilha a localização | Não |
| Compras digitais | Não |

## Antes de enviar

- [ ] Ligar o GitHub Pages: *Settings → Pages → Deploy from a branch → `main` → `/docs`*, e abrir o link da política
- [ ] Definir o e-mail de contato
- [x] Público-alvo definido: 13 anos ou mais
- [ ] Gerar o AAB sem o SDK de anúncios e conferir que o manifesto não tem a permissão `AD_ID` (o APK de teste 0.3.0 tem os dois). A política de privacidade só vale para a Play depois disso
- [ ] Pôr o link da política de privacidade nos Ajustes do jogo
- [ ] Teste fechado: contas pessoais criadas depois de 13 nov. 2023 precisam de 12 testadores inscritos por 14 dias seguidos antes de pedir a produção. Chame uns 15, porque quem sai zera a própria contagem

Regras do Google: [ficha e metadados](https://support.google.com/googleplay/android-developer/answer/9898842), [imagens](https://support.google.com/googleplay/android-developer/answer/9866151), [declaração de IA](https://support.google.com/googleplay/android-developer/answer/17262077), [segurança dos dados](https://support.google.com/googleplay/android-developer/answer/10787469), [público-alvo](https://support.google.com/googleplay/android-developer/answer/9867159), [teste fechado](https://support.google.com/googleplay/android-developer/answer/14151465).
