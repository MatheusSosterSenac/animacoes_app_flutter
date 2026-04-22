# animacoes_app_flutter

Aluno: Matheus henrique Soster
Turma: ADS 5 fase 2026

Objetivo

Criar uma interface interativa e fluida que demonstre domínio sobre os principais recursos de animação do Flutter, seguindo boas práticas de UI/UX.

Funcionalidades
Lista de itens interativos
Transição entre telas com animação
Feedback visual ao usuário
Interface moderna com Material Design 3
Animações Implementadas

1. Animação Implícita

Foi utilizada a AnimatedContainer na tela principal.

Ao clicar no container, ele altera:
Altura
Cor
A transição ocorre de forma suave com duração de 300ms

Objetivo: fornecer feedback visual ao usuário.

2. Animação Explícita

Implementada na tela de detalhes utilizando:

AnimationController
CurvedAnimation
AnimatedBuilder

A animação aplicada é de escala (zoom) no conteúdo da tela.

Curva utilizada: easeInOut
Duração: 400ms

Objetivo: tornar a entrada da tela mais fluida e agradável.

3. Hero Animation

Foi utilizada para criar uma transição suave entre:

Tela de lista (Home)
Tela de detalhes

O mesmo elemento (imagem do item) é compartilhado entre as telas usando a mesma tag.

Objetivo: criar continuidade visual entre as telas.

Material Design 3

O aplicativo utiliza:

useMaterial3: true
ColorScheme.fromSeed()
Componente FilledButton

Isso garante uma interface moderna e consistente com as diretrizes atuais do Flutter.

Widget Customizado

Foi criado um widget reutilizável chamado CustomCard.

Características:
Recebe parâmetros (título, imagem e ação)
Utilizado em múltiplos pontos da aplicação
Facilita reutilização e organização do código

Estrutura do Projeto
lib/
 ├── main.dart
 ├── models/
 │    └── item.dart
 ├── pages/
 │    ├── home_page.dart
 │    └── detail_page.dart
 └── widgets/
      └── custom_card.dart
Como Executar
Clone o repositório:
git clone <url-do-repositorio>
Acesse a pasta:
cd animacoes_app
Execute o projeto:
flutter run
