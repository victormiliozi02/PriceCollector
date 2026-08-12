# PriceCollector

Um aplicativo Android desenvolvido em Flutter para coleta de preços em pontos de venda, com suporte a scanner de código de barras e sincronização em tempo real via Firebase.

## Sobre o Projeto

**PriceCollector** é uma solução mobile para gerenciamento e coleta de dados de preços de produtos em diferentes lojas. O aplicativo foi desenvolvido como projeto acadêmico para a disciplina de Interação Humano-Computador (IHC) e demonstra a aplicação prática de boas práticas de UX/UI, arquitetura de software e integração com serviços em nuvem.

### Contexto

Este projeto é um trabalho acadêmico que combina:
- Design de interfaces com foco em usabilidade
- Arquitetura client-side escalável
- Integração com Backend as a Service (Firebase)
- Funcionalidades mobile modernas

### Principais Funcionalidades

- [x] Autenticação de usuários com email e matrícula
- [x] Gerenciamento de lojas e pontos de coleta
- [x] Leitura de código de barras via câmera (barcode scanning)
- [x] Coleta de preços de produtos
- [x] Registro de produtos coletados
- [x] Dashboard com estatísticas e visualização de dados
- [x] Perfil de usuário com gerenciamento de dados
- [x] Rastreamento de dispositivos utilizados
- [x] Exportação de dados em PDF
- [x] Gráficos de produtividade e análise de dados
- [x] Suporte multi-plataforma (Android, iOS, Web, Windows)
- [x] Sincronização em tempo real com Firestore

## Tecnologias

### Linguagem e Framework
- **Dart** (85.1% do código) - Linguagem de programação principal
- **Flutter** - Framework para desenvolvimento cross-platform
- **C++** (7.3%) - Dependências nativas para Android

### Banco de Dados
- **Firebase Firestore** - Banco de dados em tempo real (NoSQL)
- **SQLite** - Persistência local com `sqflite`

### Autenticação e Backend
- **Firebase Authentication** - Gerenciamento de usuários e autenticação
- **Firebase Core** - Configuração central do Firebase

### UI/UX
- **Material Design** - Sistema de design do Flutter
- **Google Fonts** - Tipografia customizável
- **Auto Size Text** - Responsividade de texto
- **Page Transition** - Animações de navegação
- **Flutter Animate** - Animações customizadas

### Funcionalidades
- **GoRouter** - Roteamento e navegação
- **Provider** - Gerenciamento de estado
- **Mobile Scanner** - Leitura de código de barras
- **Image Picker** - Seleção de imagens
- **Cloudinary** - Hospedagem de imagens na nuvem
- **FL Chart** - Gráficos e visualizações
- **PDF** - Geração e leitura de PDFs
- **Printing** - Funcionalidades de impressão
- **Excel** - Manipulação de arquivos Excel
- **File Picker** - Seleção de arquivos

### Storage e Sincronização
- **Shared Preferences** - Armazenamento de preferências locais
- **Path Provider** - Acesso a diretórios do sistema
- **Cached Network Image** - Cache de imagens de rede

### Utilitários
- **Timeago** - Formatação de datas relativas
- **URL Launcher** - Abertura de URLs
- **Permission Handler** - Gerenciamento de permissões
- **Intl** - Internacionalização

### Desenvolvimento
- **Flutter Lints** - Análise estática de código
- **Flutter Launcher Icons** - Geração de ícones
- **Flutter Native Splash** - Tela de carregamento nativa

## Arquitetura

O projeto segue uma arquitetura em camadas com separação clara de responsabilidades:

```mermaid
graph LR
    UI["Páginas/UI<br/>(UI Layer)"] --> Provider["Providers<br/>(State Management)"]
    Provider --> Repo["Repositories<br/>(Data Access)"]
    Repo --> Models["Models<br/>(Data Structures)"]
    Repo --> Firebase["Firebase<br/>(Backend)"]
    Repo --> SQLite["SQLite<br/>(Local Cache)"]
    
    style UI fill:#4A90E2
    style Provider fill:#7B68EE
    style Repo fill:#FF6B6B
    style Models fill:#50C878
    style Firebase fill:#FFA500
    style SQLite fill:#95A5A6
```

### Camadas Principais

1. **Presentation Layer (UI)**
   - Páginas Flutter em `lib/pages/`
   - Componentes reutilizáveis
   - Temas e estilos em `lib/theme/`

2. **State Management**
   - Providers em `lib/providers/`
   - Gerenciamento com `provider` package
   - ChangeNotifiers para atualização reativa

3. **Data Layer**
   - Repositories em `lib/repositories/`
   - Acesso a dados via Firebase e SQLite
   - Models em `lib/models/`

4. **Backend**
   - Firebase Firestore para dados sincronizados
   - Firebase Authentication para segurança

### Padrões Utilizados

- **Repository Pattern** - Abstração da camada de dados
- **Provider Pattern** - Gerenciamento de estado reativo
- **MVC adaptado** - Separação de responsabilidades
- **DTOs implícitos** - Models estruturados

## Estrutura do Projeto

```
lib/
├── main.dart                 # Entrada da aplicação, configuração de rotas
├── firebase_options.dart     # Configurações do Firebase
├── theme/
│   └── app_theme.dart       # Temas e estilos da aplicação
├── models/                   # Modelos de dados
│   ├── usuario_model.dart
│   ├── loja_model.dart
│   ├── coleta_model.dart
│   ├── demanda_model.dart
│   └── ...
├── providers/                # Gerenciamento de estado (ChangeNotifiers)
│   ├── login_provider.dart
│   ├── cadastro_provider.dart
│   ├── dashboard_provider.dart
│   ├── produto_provider.dart
│   └── ...
├── repositories/             # Acesso a dados
│   ├── auth_repository.dart  # Autenticação e usuários
│   └── ...
├── pages/                    # Telas da aplicação
│   ├── splash.dart
│   ├── login.dart
│   ├── cadastro.dart
│   ├── dashboard.dart
│   ├── loja.dart
│   ├── scanner.dart
│   ├── coleta.dart
│   └── ...
├── assets/                   # Recursos estáticos
│   ├── images/
│   ├── videos/
│   ├── audios/
│   └── pdfs/
android/                       # Configurações Android nativas
ios/                          # Configurações iOS nativas
web/                          # Configurações Web
windows/                      # Configurações Windows
test/                         # Testes
```

## Pré-requisitos

- **Flutter SDK** ^3.11.5
- **Dart SDK** (incluído no Flutter)
- **Android Studio** (para desenvolvimento Android)
- **Xcode** (para desenvolvimento iOS, macOS)
- **Firebase Project** configurado
- **Git**

### Requisitos do Sistema

- **Android**: API 21 ou superior
- **iOS**: iOS 11.0 ou superior
- **Web**: Navegador moderno com suporte a WebGL

## Configuração

### 1. Clonar o Repositório

```bash
git clone https://github.com/victormiliozi02/PriceCollector.git
cd PriceCollector
```

### 2. Configuração do Firebase

O projeto utiliza Firebase para autenticação e dados sincronizados. Você precisa:

1. Criar um projeto no [Firebase Console](https://console.firebase.google.com/)
2. Ativar Firestore Database
3. Ativar Firebase Authentication (Email/Password)
4. Ativar Cloud Storage (para armazenamento de imagens)
5. Configurar as regras de segurança do Firestore (ver seção abaixo)

#### Estrutura do Firestore

```
usuarios/
├── {uid}/
│   ├── nome: string
│   ├── email: string
│   ├── matricula: string
│   ├── empresa: string
│   └── dispositivos_utilizados/
│       └── {id}/
│           ├── modeloDispositivo: string
│           └── serialDispositivo: string

lojas/
├── {id}/
│   ├── nome: string
│   ├── endereco: string
│   └── colaborador: string (referência a usuário)

coletas/
├── {id}/
│   ├── usuarioId: string
│   ├── usuarioNome: string
│   ├── usuarioMatricula: string
│   ├── lojaId: string
│   ├── dataDePronta: timestamp
│   └── produtos: array
```

### 3. Instalar Dependências

```bash
flutter pub get
```

### 4. Configurar Firebase CLI (Opcional)

Se estiver usando FlutterFire CLI para gerenciar configurações:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

Ou copie os arquivos de configuração do Firebase Console:
- Para Android: `google-services.json` em `android/app/`
- Para iOS: `GoogleService-Info.plist` em `ios/Runner/`

### 5. Permissões Necessárias

O arquivo `pubspec.yaml` já configura as permissões. Para Android, verifique `android/app/build.gradle` para ver:
- `READ_EXTERNAL_STORAGE` - Acesso a arquivos
- `CAMERA` - Acesso à câmera (para barcode scanning)
- `INTERNET` - Conexão com internet

## Como Executar

### No Emulador Android

```bash
# Listar dispositivos disponíveis
flutter devices

# Executar no emulador padrão
flutter run

# Executar em modo release
flutter run --release
```

### No Dispositivo Físico Android

```bash
# Conectar o dispositivo via USB com debug habilitado
adb devices

# Executar
flutter run
```

### Na Web

```bash
flutter run -d chrome
```

### No Windows

```bash
flutter run -d windows
```

### No iOS

```bash
cd ios
pod install
cd ..
flutter run
```

## Banco de Dados

### Firestore (Cloud)

O projeto utiliza **Firebase Firestore** como banco de dados principal:

**Estrutura de Coleções:**
- `usuarios` - Dados de usuários cadastrados
- `lojas` - Pontos de coleta/lojas
- `coletas` - Registros de coleta de preços
- `dispositivos_utilizados` - Dispositivos utilizados por usuário (subcoleção)

**Regras de Segurança Recomendadas:**

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /usuarios/{uid} {
      allow read, write: if request.auth.uid == uid;
      match /dispositivos_utilizados/{document=**} {
        allow read, write: if request.auth.uid == uid;
      }
    }
    
    match /lojas/{document=**} {
      allow read, write: if request.auth != null;
    }
    
    match /coletas/{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

### SQLite (Local)

Para cache local e funcionalidade offline (usando `sqflite`):

```dart
import 'package:sqflite/sqflite.dart';
// Banco de dados local gerenciado nos providers
```

## Testes

Atualmente o projeto não possui testes automatizados configurados.

**Para adicionar testes**, use:

```bash
# Testes unitários
flutter test

# Testes de widget
flutter test --verbose

# Cobertura
flutter test --coverage
```

**Estrutura recomendada para testes:**

```
test/
├── unit/
├── widget/
└── integration/
```

## Funcionalidades Detalhadas

### Autenticação

- Login com email ou matrícula
- Cadastro de novos usuários
- Recuperação de senha (via Firebase)
- Sincronização automática de dados de perfil

### Gerenciamento de Lojas

- Adicionar/editar/remover lojas
- Listar lojas disponíveis
- Associar lojas a colaboradores

### Coleta de Preços

- Scannear código de barras de produtos
- Registrar preço do produto
- Visualizar histórico de coletas
- Exportar dados em PDF

### Dashboard

- Visualização de estatísticas
- Gráficos de produtividade
- Resumo de coletas por período

### Perfil de Usuário

- Gerenciamento de dados pessoais
- Histórico de dispositivos utilizados
- Alteração de senha e email

## CI/CD

Atualmente não há workflows de CI/CD configurados no repositório.

**Para implementar GitHub Actions**, crie um arquivo `.github/workflows/build.yml`:

```yaml
name: Build

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: subosito/flutter-action@v2
      - run: flutter pub get
      - run: flutter analyze
      - run: flutter test
      - run: flutter build apk --release
```

## Decisões Técnicas

### GoRouter vs Navigator 2.0
Utilizamos [GoRouter](https://pub.dev/packages/go_router) para roteamento porque oferece:
- API declarativa clara
- Suporte a rotas nomeadas
- Deep linking automático
- Melhor performance que Navigator 2.0

### Provider para State Management
Escolhido por:
- Simplicidade e performance
- Integração com BuildContext
- ChangeNotifiers para gerenciamento reativo
- Comunidade ativa

### Firebase como Backend
Razões:
- Backend-as-a-Service reduz complexidade
- Autenticação gerenciada
- Sincronização em tempo real com Firestore
- Cloud Storage para imagens
- Sem servidor para manter

### SQLite Local
Suporte offline através de cache local com sqflite, permitindo:
- Funcionalidade sem conectividade
- Performance melhorada em listas grandes
- Sincronização posterior com Firestore

## Decisões de Arquitetura

1. **Separação em Camadas**
   - Lógica de negócio isolada em Providers
   - Acesso a dados via Repositories
   - UI responsável apenas por apresentação

2. **Reuso de Componentes**
   - Componentes reutilizáveis em `lib/components/`
   - Temas centralizados

3. **Tratamento de Erros**
   - Exceções customizadas do Firebase
   - Mensagens de erro user-friendly
   - Logs para debugging

4. **Validação**
   - Validação de entrada em Providers
   - Regras de negócio centralizadas

## Melhorias Futuras

- [ ] Implementar testes automatizados (unitários, widget e integração)
- [ ] Adicionar suporte a sincronização offline com conflito resolution
- [ ] Implementar autenticação biométrica (fingerprint, face recognition)
- [ ] Adicionar funcionalidade de chat para comunicação entre colaboradores
- [ ] Implementar sistema de notificações push
- [ ] Criar dashboard web para análise centralizada de dados
- [ ] Adicionar suporte a múltiplos idiomas (i18n)
- [ ] Implementar versionamento offline de dados
- [ ] Criar API REST para integração com sistemas externos
- [ ] Implementar analytics para rastreamento de comportamento do usuário
- [ ] Adicionar temas light/dark mode com persistência
- [ ] Melhorar performance de listas grandes com virtualization

## Autor

**Victor Miliozi**
- GitHub: [@victormiliozi02](https://github.com/victormiliozi02)

## Licença

Este projeto não possui licença especificada. Verifique com o autor para informações sobre uso e distribuição.

---

**Nota:** Este é um projeto acadêmico desenvolvido para fins educacionais na disciplina de Interação Humano-Computador (IHC).
