# Implementação da Tela de Transferência

## Criação da tela de transferência
Primeiramente foi feita a construção da tela de transferência sob a issue  [#40 Criar tela de transferência ](https://github.com/ES2-UFPI/Troca-Livros/issues/40). Ela aparece quando um usuário aceita uma proposta de outro usuário. Nessa issue defini os ícones e cores assim como a posição dos botões na tela.

## Alimentação dos dados a tela
Primeiramente foi feita a construção da tela de transferência sob a issue  [#42 Alimentação dos dados a tela ](https://github.com/ES2-UFPI/Troca-Livros/issues/42). Nessa issue defini os Dados da troca como: os livros, o lugar e o horário na tela.

# Assim ficou a tela de transferência com os dados da troca.
![WhatsApp Image 2022-05-15 at 19 29 21](https://user-images.githubusercontent.com/54710922/168497379-8aee891d-cef5-4593-b733-593cd7dcec82.jpeg)

***
Ela mostra o nome dos livros que serão trocados, o lugar, o status da transferência e o horário na tela. Assim como a opção Finalizar ou Cancelar.

# Caso a opção Finalizar seja selecionada
![WhatsApp Image 2022-05-15 at 19 30 10](https://user-images.githubusercontent.com/54710922/168497377-50fccbd0-e8c5-45dc-aa21-a37a382e57e7.jpeg)

***
Essa mensagem irá aparecer na tela do usuário. Indicando que a troca foi finalizada.

# Caso a opção Cancelar seja selecionada
![WhatsApp Image 2022-05-15 at 19 29 41](https://user-images.githubusercontent.com/54710922/168497376-a2e6b3e7-5524-4fc2-be80-47138c7a02e6.jpeg)

***
Um popup aparece ao usuário perguntando se ele deseja prosseguir com a ação e caso seja escolha a opção SIM essa mensagem aparece indicando que a transferência foi finalizada.

![WhatsApp Image 2022-05-15 at 19 30 35](https://user-images.githubusercontent.com/54710922/168497378-90c3cdbe-544d-4cc8-ba0c-7ba279b410eb.jpeg)

# Teste da transferência
O teste foi feito sob a issue  [#43 Teste para tela de transferência ](https://github.com/ES2-UFPI/Troca-Livros/issues/43).
Os testes são:
1. Todos os dados são válidos, ou seja, caso o nome dos livros, do local, a data sejam válidos e o status da transferência seja open. A transferência é válida
2. O nome de um dos livros é vazio, logo a transferência é inválida.
3. O local de encontro é vazio, logo a transferência é inválida.
4. A data é anterior a 2020, logo a transferência é inválida.
5. A data atual é somada a 30 dias logo uma data futura gerando uma transferência é inválida.