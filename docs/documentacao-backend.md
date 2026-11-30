# HelpPet — Documentação do Back-end

## 1. Objetivo

Documentar a estrutura do back-end do HelpPet, apresentando os serviços utilizados para autenticação, armazenamento de dados e integração com serviços externos.

## 2. Tecnologias utilizadas

- Kotlin
- Firebase Authentication
- Cloud Firestore
- Firebase Cloud Messaging (FCM)
- API ImgBB
- OkHttp

## 3. Autenticação de usuários

O Firebase Authentication é utilizado para gerenciar a autenticação dos usuários e permitir o acesso às funcionalidades do aplicativo.

## 4. Banco de dados

O Cloud Firestore é utilizado para armazenar e consultar as informações do aplicativo.

As principais coleções identificadas são:

- usuarios: informações dos usuários.
- animais: publicações e registros dos animais.
- pedidos_adocao: solicitações de adoção.
- notificacoes: registros de notificações.

## 5. Integração com serviços externos

O aplicativo possui integração com a API ImgBB para envio de imagens e com o WhatsApp para facilitar o contato entre usuários.

O Firebase Cloud Messaging integra a estrutura de notificações do aplicativo.

## 6. Manutenção do back-end

A manutenção deve contemplar:

- Verificação das permissões de acesso.
- Tratamento de falhas de comunicação.
- Validação e consistência dos dados.
- Proteção das informações dos usuários.
- Monitoramento das integrações externas.

## 7. Considerações finais

A utilização dos serviços Firebase permite centralizar a autenticação e o armazenamento de informações do HelpPet.

As regras de acesso do ambiente remoto ainda precisam ser verificadas.

Esta documentação registra a estrutura existente, sem realizar alterações no código-fonte do aplicativo.
