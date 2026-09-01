# 1. Conceito de Teste de Software
O teste de software é um conjunto de atividades realizadas durante o desenvolvimento e a manutenção de um sistema com o objetivo de verificar se ele funciona corretamente e atende aos requisitos definidos. Por meio dos testes, é possível identificar erros, falhas e comportamentos inesperados antes que o software seja disponibilizado aos usuários.
O teste não serve apenas para encontrar erros. Ele também ajuda a avaliar a qualidade do sistema, verificar se as necessidades dos usuários estão sendo atendidas e diminuir os riscos de problemas durante sua utilização. Dessa forma, os testes são importantes para aumentar a confiabilidade do software e evitar prejuízos causados por falhas.
Os testes de software podem avaliar diferentes aspectos de uma aplicação. De maneira geral, eles podem ser classificados em testes funcionais e testes não funcionais. Os testes funcionais verificam se o sistema executa corretamente as funções que foram especificadas, enquanto os testes não funcionais avaliam características relacionadas à qualidade do sistema, como desempenho, segurança e usabilidade.
 
# 2. Testes Funcionais
## 2.1 O que são testes funcionais?
Os testes funcionais são realizados para verificar se as funcionalidades de um sistema estão funcionando de acordo com os requisitos estabelecidos. Eles analisam o comportamento do software a partir de determinadas entradas e verificam se o resultado obtido corresponde ao resultado esperado.
Por exemplo, em um sistema de compras, uma das funcionalidades pode ser permitir que o usuário realize login. Um teste funcional verificaria se, ao informar um usuário e uma senha válidos, o sistema permite corretamente o acesso à conta.

## 2.2 Qual é o objetivo dos testes funcionais?
O principal objetivo dos testes funcionais é garantir que o software execute corretamente as funções para as quais foi desenvolvido. Eles verificam se os requisitos foram implementados de maneira adequada e se as ações realizadas pelo usuário produzem os resultados esperados.
Além disso, esses testes ajudam a identificar defeitos antes que o sistema chegue ao usuário final. Dessa maneira, problemas podem ser corrigidos durante o desenvolvimento, reduzindo custos e evitando impactos maiores após a implantação do software.

## 2.3 Principais características
Os testes funcionais possuem como principal característica o foco nas funcionalidades do sistema. Eles são baseados nos requisitos e procuram verificar o comportamento esperado da aplicação.
Esses testes podem ser realizados manualmente por profissionais de testes ou automaticamente utilizando ferramentas de automação. Também podem utilizar tanto dados válidos quanto inválidos, permitindo verificar como o sistema se comporta em diferentes situações.
Outra característica importante é que os testes funcionais podem ser aplicados em diferentes níveis. Eles podem verificar uma pequena parte do programa, como uma função, ou analisar o sistema completo.

## 2.4 Exemplos de testes funcionais
Existem diversos exemplos de testes funcionais. Entre eles estão:
•	Testar se o usuário consegue realizar login utilizando e-mail e senha corretos.
•	Testar se o sistema impede o login quando uma senha incorreta é informada.
•	Testar se um novo usuário consegue realizar seu cadastro.
•	Testar se um produto pode ser adicionado ao carrinho de compras.
•	Testar se o usuário consegue finalizar uma compra e realizar o pagamento.
•	Testar se o sistema consegue recuperar uma senha esquecida.
•	Testar se uma pesquisa retorna resultados relacionados ao termo informado.
Esses exemplos mostram que os testes funcionais estão diretamente relacionados às ações e funcionalidades que o sistema deve oferecer ao usuário.

## 2.5 Tipos de testes funcionais
Existem diferentes tipos de testes funcionais. Os testes unitários verificam pequenas partes do sistema, como funções ou métodos. Já os testes de integração verificam se diferentes componentes conseguem funcionar corretamente em conjunto.
Os testes de sistema avaliam o software como um todo, verificando se ele atende aos requisitos estabelecidos. Os testes de aceitação, por sua vez, verificam se o sistema atende às necessidades do cliente ou usuário e se está pronto para ser aceito.
Também existem os testes de regressão, que são realizados depois de alterações ou correções no software para verificar se as mudanças não causaram problemas em funcionalidades que anteriormente estavam funcionando.
 
# 3. Testes Não Funcionais

## 3.1 O que são testes não funcionais?
Os testes não funcionais são utilizados para avaliar características relacionadas à qualidade e ao comportamento do sistema. Diferentemente dos testes funcionais, eles não estão concentrados apenas naquilo que o software faz, mas principalmente em como ele realiza suas funções.
Por exemplo, um sistema pode permitir que o usuário faça login corretamente. Entretanto, se o processo levar muito tempo ou se houver riscos de segurança, o sistema poderá apresentar problemas não funcionais.
Por isso, os testes não funcionais são importantes para verificar se o software apresenta qualidade suficiente para ser utilizado de maneira adequada.

## 3.2 Qual é o objetivo dos testes não funcionais?
O objetivo dos testes não funcionais é verificar se o sistema atende aos requisitos relacionados às suas características de qualidade. Eles procuram avaliar aspectos como velocidade, segurança, facilidade de uso, estabilidade e capacidade de suportar diferentes condições de utilização.
Esses testes são importantes porque um software pode funcionar corretamente do ponto de vista das funcionalidades e, mesmo assim, apresentar uma experiência ruim para o usuário. Um sistema muito lento, por exemplo, pode realizar todas as funções previstas, mas ainda ser considerado inadequado.

## 3.3 Principais características
Os testes não funcionais possuem como característica principal a avaliação de aspectos de qualidade do software. Eles podem envolver medições e condições específicas para verificar o comportamento da aplicação.
Entre os aspectos que podem ser avaliados estão o tempo de resposta, a quantidade de usuários suportada, a proteção dos dados, a facilidade de utilização e a capacidade de funcionamento em diferentes dispositivos e ambientes.
Eles também podem ser realizados manualmente ou de forma automatizada e podem ocorrer durante diferentes etapas do desenvolvimento do software.

 
# 4. Principais Categorias de Testes Não Funcionais
## 4.1 Testes de desempenho
Os testes de desempenho avaliam a velocidade e o comportamento do sistema quando ele é submetido a diferentes quantidades de trabalho. O objetivo é verificar se a aplicação apresenta um tempo de resposta adequado e se consegue utilizar seus recursos de maneira eficiente.
Por exemplo, pode-se verificar quanto tempo uma página demora para carregar ou quanto tempo o sistema leva para responder a uma solicitação. Também é possível testar como o sistema se comporta quando vários usuários acessam a aplicação ao mesmo tempo.

## 4.2 Testes de segurança
Os testes de segurança verificam se o software consegue proteger seus dados e impedir acessos não autorizados. Esse tipo de teste é especialmente importante em sistemas que armazenam informações pessoais, financeiras ou confidenciais.
Um exemplo seria tentar acessar uma área administrativa utilizando uma conta que não possui autorização. Também pode ser verificado se um usuário consegue visualizar informações pertencentes a outro usuário.

## 4.3 Testes de usabilidade
Os testes de usabilidade avaliam a facilidade com que as pessoas conseguem utilizar um sistema. O objetivo é verificar se a interface é compreensível, se as funções são fáceis de encontrar e se os usuários conseguem realizar suas tarefas sem dificuldades desnecessárias.
Por exemplo, pode-se pedir para uma pessoa que nunca utilizou um determinado aplicativo realizar uma compra. Se ela conseguir concluir o processo facilmente, isso indica que o sistema apresenta uma boa usabilidade.

## 4.4 Testes de compatibilidade
Os testes de compatibilidade verificam se o software funciona corretamente em diferentes ambientes. No caso de uma aplicação web, por exemplo, pode ser necessário verificar seu funcionamento em diferentes navegadores, sistemas operacionais, computadores e dispositivos móveis.
Um site pode funcionar corretamente em um computador, mas apresentar problemas em um smartphone. Da mesma forma, pode funcionar em um navegador e apresentar erros em outro. Os testes de compatibilidade procuram identificar esse tipo de problema.

## 4.5 Testes de confiabilidade
Os testes de confiabilidade verificam a capacidade do sistema de funcionar corretamente durante determinado período, sem apresentar falhas inesperadas.
Um exemplo seria deixar uma aplicação funcionando continuamente durante vários dias para verificar se ocorrem travamentos, interrupções ou perda de informações. Também pode ser verificado se o sistema consegue se recuperar adequadamente após uma falha.

## 4.6 Testes de escalabilidade
Os testes de escalabilidade avaliam a capacidade do software de acompanhar o crescimento da demanda. Um sistema pode funcionar perfeitamente com poucos usuários, mas apresentar problemas quando o número de acessos aumenta.
Para realizar esse tipo de teste, pode-se aumentar gradualmente a quantidade de usuários ou de dados processados e observar se o sistema consegue continuar funcionando de maneira adequada.
 
# 5. Exemplos de Testes Não Funcionais
Existem diversos exemplos de testes não funcionais que podem ser aplicados a um software. Alguns dos principais são:
•	Verificar se uma página responde em até dois segundos, avaliando seu desempenho.
•	Verificar se o sistema suporta milhares de usuários simultaneamente, avaliando carga e escalabilidade.
•	Tentar acessar uma área administrativa sem possuir autorização, avaliando a segurança.
•	Verificar se usuários conseguem utilizar uma aplicação sem dificuldades, avaliando a usabilidade.
•	Verificar se um site funciona corretamente em diferentes navegadores e celulares, avaliando a compatibilidade.
•	Manter um sistema funcionando durante vários dias para verificar se ele apresenta falhas, avaliando a confiabilidade.
•	Interromper um serviço e verificar se o sistema consegue voltar a funcionar corretamente, avaliando sua capacidade de recuperação.
Dessa forma, os testes não funcionais permitem avaliar não apenas se o software funciona, mas também se ele possui características de qualidade adequadas às necessidades dos usuários.
 
# 6. Diferença entre Testes Funcionais e Não Funcionais
A principal diferença entre os testes funcionais e não funcionais está no que cada um procura avaliar. Os testes funcionais estão relacionados às funções que o software deve executar, enquanto os testes não funcionais estão relacionados às características e à qualidade dessas funções.
Por exemplo, em um aplicativo bancário, um teste funcional poderia verificar se o usuário consegue realizar uma transferência. Já um teste não funcional poderia verificar se essa transferência é realizada rapidamente, se os dados são protegidos e se o sistema consegue continuar funcionando quando milhares de usuários utilizam o aplicativo simultaneamente.
Portanto, os dois tipos de testes são complementares. Para que um software seja considerado de qualidade, não basta que suas funcionalidades estejam corretas. É necessário também que ele seja seguro, confiável, fácil de utilizar, compatível com diferentes ambientes e capaz de apresentar um desempenho adequado.
 
# 7. Conclusão
Os testes de software são essenciais para garantir a qualidade dos sistemas e reduzir os riscos de falhas. Por meio deles, é possível verificar se os requisitos foram atendidos, identificar problemas e aumentar a confiança no software antes e depois de sua disponibilização.
Os testes funcionais são responsáveis por verificar se as funcionalidades do sistema estão funcionando de acordo com o que foi especificado. Eles podem ser aplicados em diferentes níveis e incluem testes unitários, de integração, de sistema, de aceitação e de regressão. Exemplos comuns são testes de login, cadastro, pagamento, pesquisa e recuperação de senha.
Já os testes não funcionais avaliam aspectos relacionados à qualidade do sistema, como desempenho, segurança, usabilidade, compatibilidade, confiabilidade e escalabilidade. Esses testes são importantes porque um sistema pode apresentar todas as funcionalidades esperadas e ainda possuir problemas que prejudicam sua utilização.
Assim, a realização conjunta de testes funcionais e não funcionais permite uma avaliação mais completa do software. Enquanto os testes funcionais verificam se o sistema faz o que deveria fazer, os testes não funcionais verificam se ele faz isso de maneira adequada, segura, eficiente e confiável.

