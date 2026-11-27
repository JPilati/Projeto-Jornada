# Projeto Jornada

App em Flutter para controlar os documentos, os colaboradores e a frota de uma empresa. Dentro do app ele se chama Hub Digital Ribas.

Versão web: https://jpilati.github.io/Projeto-Jornada/

## Funcionalidades

- Login com matrícula e senha. No primeiro acesso, o colaborador precisa trocar a senha que recebeu.
- Dois perfis de acesso. O administrador cadastra colaboradores, veículos, equipamentos e documentos. O operador consulta a frota e os documentos.
- Cadastro de colaboradores, com filtro de ativos e inativos
- Cadastro de veículos e equipamentos, com status Ativo ou Manutenção
- Envio de documentos em PDF ou imagem, com visualizador de PDF dentro do app
- Leitura de texto em fotos (OCR): o app preenche os dados de um equipamento a partir da foto do documento e encontra a data de validade nos documentos da empresa
- Tema escuro e opção de aumentar o tamanho da letra

O OCR usa o Google ML Kit, que só funciona no Android e no iOS. Na versão web, o resto do app funciona normalmente.

## Tecnologias

- Flutter e Dart
- Firebase Authentication para o login
- Cloud Firestore para os dados de usuários, equipamentos e documentos
- Supabase Storage para guardar os arquivos enviados
- Google ML Kit para o OCR
- Syncfusion PDF Viewer para abrir os PDFs

## Como rodar

Com o [Flutter](https://docs.flutter.dev/get-started/install) instalado:

```
flutter pub get
flutter run
```

Para abrir no navegador, use `flutter run -d chrome`.

---

### Outros projetos

- [Arquitetura de Software](https://github.com/JPilati/Avaliacao-Arquitetura-de-Software): projeto em equipe com a arquitetura de uma editora digital
- [RecipeApp](https://github.com/JPilati/RecipeApp): site de receitas em Python (Flask) e MySQL
- [Front-End](https://github.com/JPilati/Front-End): aulas e exercícios de HTML, CSS e JavaScript · [Site](https://jpilati.github.io/Front-End/)
- [Calculadora](https://github.com/JPilati/Calculadora): calculadora simples em HTML, CSS e JavaScript · [Site](https://jpilati.github.io/Calculadora/)

[Ver todos os projetos no meu perfil](https://github.com/JPilati)
