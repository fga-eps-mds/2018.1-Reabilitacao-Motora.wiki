# Histórico de Versões

Data|Versão|Descrição|Autor
-|-|-|-
08/03/2018|0.0.0|Criação da Introdução, Instalação, Scripts como Comportamento de Componentes e Criando Scripts no Unity |Arthur Diniz
09/03/2018|0.0.1| Criação de Variáveis, Funções, Estruturas Condicionais e Loops   ... |Arthur Diniz


## 0. Summary

[1. Introdução](#1-introdução)

[2. Instalação](#2-instalação)

[3. Script](#3-script)

-----

## 1. Introdução

<p align="justify"> &emsp;&emsp;Unity é um motor de jogo multi-plataforma desenvolvido pela Unity Technologies, que é usado principalmente para desenvolver jogos 3D e 2D e simulações para computadores, consoles e dispositivos móveis. Primeiro anunciado apenas para OS X na Conferência Mundial de Desenvolvedores da Apple em 2005, desde então foi estendido para atingir 27 plataformas. Foram lançadas seis versões principais do Unity.</p>

## 2. Instalação

[Download Unity](https://store.unity.com/download?ref=personal)

## 3. Scripting

![software](https://user-images.githubusercontent.com/18387694/37229367-7fba7af8-23c2-11e8-807d-d4d0b0ce31fa.jpg)

### 3.1 Scripts como Comportamento de Componentes

#### 3.1.1 Introdução a Scripts

<p align="justify"> &emsp;&emsp;Os scripts devem ser considerados como **componentes de comportamento**, assim como outros objetos no Unity eles podem aplicados em objetos no _inspector_. Com o script é possível acessar variáveis de rotação, translação, posição, entre outras de um objeto.</p>

<p align="justify"> &emsp;&emsp;No trecho de código abaixo podemos observar que quando uma tecla for apertada o objeto irá mudar de cor. Teclas correspondentes às seguintes cores: R =  red(vermelho), G = green(verde), B = blue(azul).</p>

<img src="https://user-images.githubusercontent.com/18387694/37173598-cbf5cc7c-22f2-11e8-8fb3-1a40f59f4bee.png">

#### 3.1.2 Criando Scripts no Unity
<p align="justify"> &emsp;&emsp;Existem várias maneiras de criar scripts no unity, a seguir mostraremos 3 delas.</p>

<div style="display: block;">
<h2>Pastas</h2>
  <img src="https://user-images.githubusercontent.com/18387694/37171802-cb8d2b7c-22ed-11e8-99ed-20107f49d29c.png"
  width= 400
  style="text-align: center; margin-top: 10px">
  <h2>Menu</h2>
  <img src="https://user-images.githubusercontent.com/18387694/37171803-cbbdb6c0-22ed-11e8-8375-5e443c051b41.png"
  width = 400
  style ="text-align: center; margin-top: 10px">
  <h2>Dentro do Objeto</h2>
  <img src="https://user-images.githubusercontent.com/18387694/37171805-cc21505e-22ed-11e8-8c4d-2b223345a508.png"
  width= 300
  style="text-align: center; margin-top: 10px">
  <img src="https://user-images.githubusercontent.com/18387694/37171804-cbed66cc-22ed-11e8-9d5c-9fb5ca480320.png"
  width= 200
  style="text-align: center; float: ">
  ]</div>


### 3.2 Variaveis e Funções
#### 3.2.1 Variaveis
<p align="justify"> &emsp;&emsp;Pense nas variáveis como caixas que contem informações e são necessárias tipos diferentes de caixa para diferentes tipos de informações.</p>

* Modelo
  > type nameOfVariable

  > type nameOfVariable = value;

* Exemplo

![playerlife](https://user-images.githubusercontent.com/18387694/37226089-9547a46e-23b7-11e8-92ec-c3090904e073.png)

#### 3.2.2 Funções
<p align="justify"> &emsp;&emsp;As funções normalmente server para executar alguma ação em cima de variáveis e parâmetros. Podem conter retorno. No caso da função conter um retorno terá que ser especificado o tipo de retorno em sua declaração antes de seu nome. Veja os modelos e exemplos abaixo.</p>

* Modelo
  > type nameOfFunction() {}

  > type FunctionName(type parameterName) {}

* Exemplo

![function](https://user-images.githubusercontent.com/18387694/37226356-68cfec2e-23b8-11e8-863a-73d60e6526e6.png)

#### 3.3 Estruturas Condicionais
#### 3.3.1 if
<p align="justify"> &emsp;&emsp;Normalmente em seu código, será necessário tomar decisões baseado em uma condição</p>

* Modelo
  > if (condition) {}

*  Example

![functions2](https://user-images.githubusercontent.com/18387694/37226989-74a8c74e-23ba-11e8-87e7-c08f2e03e429.png)



#### 3.3.2 else
<p align="justify"> &emsp;&emsp;O `else` normalmente é usado para tratar a condição oposta do `if`</p>

* Modelo
  > if (condition) { ... } else { ... }

*  Exemplo

![functions3](https://user-images.githubusercontent.com/18387694/37227141-f98364c4-23ba-11e8-948c-3a6b7c7f845b.png)

#### 3.3.3 else if
<p align="justify"> &emsp;&emsp;O `else if()` normalmente é usado para testar passar todos os casos de if testando assim todas as condições indentadas nele.</p>

* Modelo
  > if (condition) { ... } else if(condition){ ... }

*  Exemplo

![functions4](https://user-images.githubusercontent.com/18387694/37227273-83fb80c8-23bb-11e8-9905-07b213e1f2e8.png)


### 3.4 Loops
<p align="justify"> &emsp;&emsp;Loops em programação é um meio de repetir linhas de código, está sempre referenciado por um iterador</p>

#### 3.4.1 while
<p align="justify"> &emsp;&emsp;No `while` começamos com a palavra chave `while`, então nos parênteses `()` teremos a condição. O conteúdo do loop se repetirá  enquanto a condição se permanecer verdadeira. O código dentro das chaves `{}` representa o corpo do loop, será esse código que vai se repetir. </p>

*  Exemplo

![while](https://user-images.githubusercontent.com/18387694/37227731-0bfe7fb0-23bd-11e8-8b40-7d1ea66cc2bf.png)


#### 3.4.2 do while
<p align="justify"> &emsp;&emsp;No `do while` quase idêntico com o while loop com uma mudança. `while` loops testam a condição antes do corpo do loop, enquanto `do while` loops testam a condição no final do corpo do loop, isso garante que o corpo do loop execute pelo menos 1 vez.</p>

*  Exemplo

![do while](https://user-images.githubusercontent.com/18387694/37227955-b6ec43ee-23bd-11e8-86cb-53250034d345.png)

#### 3.4.3 for
<p align="justify"> &emsp;&emsp;No `for` começamos com a palavra chave `for`, então nos parênteses `()` teremos três específicas seções.A primeira seção é opcional e nos da um lugar para declarar e inicializar as variáveis que precisemos usar, essa seção irá rodar apenas uma vez no começo do loop. Na próxima seção temos a condição que tem que ser satisfeita, essa seção vai ser avaliada após cada iteração do loop. Finalmente na terceira seção que também é opcional, ela permite o decremento ou incrementação de qualquer variável que quisermos, essa seção vai rodar toda a iteração do loop.É importante notar que cada seção vai ser dividida por `;` e não `:`. O código dentro das chaves `{}` representa o corpo do loop, será esse código que se repetirá. </p>

*  Exemplo

 ![for](https://user-images.githubusercontent.com/18387694/37228397-459022c2-23bf-11e8-959c-a4b43c46cdf0.png)

#### 3.4.4 foreach
<p align="justify"> &emsp;&emsp;O `foreach` loop é muito útil para iterar coleções de dados como arrays. No exemplo iremos criar um array contendo 3 strings com devidos valores. O `foreach` basicamente faz o loop de uma coleção item por item até alcançar o final da coleção, quando chegar no final o loop para. Começamos com a palavra chave `foreach`, então nos parênteses `()` vamos declarar uma variável com o mesmo tipo da coleção que vamos fazer o loop. Seguimos os parentesis com a palavra `in` e o nome da coleção que desejamos fazer o loop. O código dentro das chaves `{}` representa o corpo do loop, será esse código que se repetirá. </p>

*  Exemplo

![foreach](https://user-images.githubusercontent.com/18387694/37228799-9f10dd68-23c0-11e8-84fe-abb88c9b34bf.png)


#### 3.5 Classes
#### 3.6 Scope and Access Modifiers
#### 3.7 Instancias
#### 3.8 Arrays
#### 3.9 Enumeração
#### 3.10 Switch
#### 3.11 DatatypeScript


---

#### 3.12 Unity Awake() e Start()
#### 3.13 Unity Update() e FixedUpdate()
#### 3.14 Vertor2 e Vector3
#### 3.15 Componentes
  * 3.15.1 Habilitando
  * 3.15.2 Desabilitanto
  * 3.15.3 GetComponent()

#### 3.16 Ativando e Destruindo GameObjects
#### 3.17 Translação e Rotação (Translate and Rotate)
#### 3.18 Camera -> seguir objetos
#### 3.19 Interpolação Linear e Aplicações

#### 3.20 Inputs
  * 3.20.1 GetButton()
  * 3.20.2 GetKey()
  * 3.20.3 GetAxis()
  * 3.20.4 OnMouseDown()
  
#### 3.21 Delta Time
#### 3.22 DatatypeScript
#### 3.23 Invocar Funcões
