<div align="center">
<img src="https://hermes.digitalinnovation.one/assets/diome/logo-full.svg" alt="Logo Bootcamp" width="80">
<h1>DIO BOOTCAMP</h1>
<img src="https://assets.dio.me/Ypa0a_wYeZqQ_cKqtU1uiwbYknySjeGRUmwnQ8gVHqg/f:webp/h:120/q:80/L3RyYWNrcy9iZjZjOWIwYS0wY2FjLTRkMjYtYTIzNy00NWVmODlkZDgwYjIucG5n" alt="Logo Bootcamp" width="220">
</div>

#  :bank: Desafio: Otimizando o Sistema Bancário com Funções Python


## :memo: Objetivo Geral
Dividir as funções de saque, depósito e extrato em
 funções.  Desenvolver duas novas funcionalidades: registrar usuário (cliente) e abrir conta bancária.

## :battery: Linguagem utilizada
[![My Stack](https://skillicons.dev/icons?i=py)](https://skillicons.dev)

## :punch: Desafio
Precisamos deixar nosso código mais modularizado, para isso vamos criar funções para as operações existentes: sacar,
depositar e visualizar histórico. Além disso, para a versão 2 do nosso sistema precisamos criar duas novas funções: criar
usuário (cliente do banco) e criar conta corrente (vincular com usuário).

## :knife: Separação em funções
É necessário desenvolver funções para todas as operações do sistema.  Para praticar o que foi ensinado neste módulo, cada
 função terá uma regra para a passagem de argumentos.  O retorno e a maneira como serão nomeadas podem ser determinados por
 você achar mais conveniente.

## :heavy_minus_sign: Saque
A função saque deve aceitar os argumentos somente por nome (keyword only).  Sugestão de argumentos: saldo, quantia, extrato,
 limite, quantidade_de_saque, limite_de_saque.  Sugestão de resposta: saldo e extrato.

## :heavy_plus_sign: Depósito
A função depósito deve aceitar os argumentos somente por posição (positional only).  Sugestão de argumentos: saldo, quantia, demonstrativo.  Sugestão de resposta: saldo e extrato.

## :tomato:	Extrato
A função extrato deve aceitar argumentos tanto por posição quanto por nome (positional only e keyword only).  Argumentos posicionais: saldo; argumentos nomeados: extrato.

## :new: Novas funções
É necessário desenvolver duas novas funções: criar usuário e criar conta corrente.  Sinta-se à vontade para adicionar mais funcionalidades, como, por exemplo, listar contas.

## :bust_in_silhouette: Criar usuário (cliente)
O programa precisa guardar os usuários em uma lista, sendo que um usuário é definido por: nome, data de nascimento, CPF e
 localização.  O endereço é uma string no formato: logradouro, número - bairro - cidade/sigla do estado.  Deve ser guardado
 apenas os dígitos do CPF.  Não é possível registrar dois usuários com o mesmo CPF.

## :money_with_wings: Criar conta corrente
O programa deve manter uma lista de contas, cada uma composta por: agência, número da conta e usuário.  A quantidade
 da conta é sequencial, começando em `1`.  A agência tem um número fixo: `0001`.  O usuário pode possuir várias contas, porém uma
 conta é de propriedade exclusiva de um único usuário.

<br>

> [!NOTE]
> Para vincular um usuário a uma conta, filtre a lista de usuários buscando o número do CPF informado para cada usuário da lista.

## :placard: Referência
:link: Link do primeiro desafio: [Otimizando o Sistema Bancário com Funções Python](https://github.com/walterowisk/DIO_LabProject-SistemaBancarioComPython)

<br>