# HelpPet — Integração com Firebase

## 1. Objetivo

Documentar a integração do aplicativo HelpPet com os serviços Firebase, apresentando os recursos utilizados para autenticação, gerenciamento de dados e notificações.

## 2. Firebase Authentication

Responsável pelo gerenciamento da autenticação dos usuários, permitindo o acesso às funcionalidades do aplicativo.

## 3. Cloud Firestore

Banco de dados utilizado para armazenar, consultar e atualizar as informações do HelpPet.

As principais informações armazenadas são:

- Dados dos usuários.
- Cadastro de animais desaparecidos.
- Cadastro de animais encontrados.
- Animais disponíveis para adoção.
- Solicitações de adoção.
- Registros de notificações.

## 4. Firebase Cloud Messaging (FCM)

Utilizado na estrutura de notificações do aplicativo.

O projeto possui o arquivo MyFirebaseMessagingService.kt, relacionado ao recebimento de mensagens, além da implementação para obtenção do token do dispositivo.

## 5. Configuração do Firebase

A integração é configurada por meio dos seguintes componentes:

- Arquivo google-services.json.
- Plugin com.google.gms.google-services.
- Firebase BoM 32.7.0.
- Dependências Firebase declaradas no Gradle.

Esses componentes permitem a comunicação entre o aplicativo Android e os serviços Firebase.

## 6. Manutenção e segurança

Para garantir a continuidade dos serviços, recomenda-se:

- Verificar as regras de acesso ao Firestore.
- Monitorar possíveis falhas de autenticação.
- Verificar a consistência dos dados armazenados.
- Validar o funcionamento das notificações.
- Manter as dependências atualizadas.
- Proteger as informações dos usuários.

## 7. Considerações finais

A integração com Firebase constitui uma parte importante da arquitetura do HelpPet, oferecendo recursos de autenticação, persistência de dados e notificações.

A configuração remota e a entrega de notificações de ponta a ponta ainda precisam ser verificadas.

Esta documentação apresenta os recursos identificados no projeto, sem modificar o código-fonte do aplicativo.
