# **Classe RigidbodyCinematic**
Estrutura em PhysicsEngine/Rigidbody

## **Descrição**

Controle da posição de um objeto através de simulação física.

Adicionar um componente Rigidbody a um objeto colocará seu movimento sob o controle do mecanismo de física do Unity. Mesmo sem adicionar nenhum código, um objeto Rigidbody será puxado para baixo por gravidade e reagirá a colisões com objetos recebidos se o componente Collider correto também estiver presente.

## **Propriedades**
**col**&nbsp;&nbsp;&nbsp;&nbsp;```A colisão do rigidbody.```<br/>
**mass**&nbsp;&nbsp;&nbsp;&nbsp;```A massa do rigidbody.```<br/>
**drag**&nbsp;&nbsp;&nbsp;&nbsp;```Ele arraste o objeto.```<br/>
**useGravity**&nbsp;&nbsp;&nbsp;&nbsp;```Controla se a gravidade afeta esse rigidbody.```<br/>
**gravity**&nbsp;&nbsp;&nbsp;&nbsp;```A velocidade constante da gravidade.```<br/>
**isKinematic**&nbsp;&nbsp;&nbsp;&nbsp;```Controla se a física afeta o rigidbody.```<br/>
**pX**&nbsp;&nbsp;&nbsp;&nbsp;```Congele o movimento ao longo do eixo X.```<br/>
**pY**&nbsp;&nbsp;&nbsp;&nbsp;```Congele o movimento ao longo do eixo Y.```<br/>
**pZ**&nbsp;&nbsp;&nbsp;&nbsp;```Congele o movimento ao longo do eixo Z.```<br/>
**velocity**&nbsp;&nbsp;&nbsp;&nbsp;```O vetor de velocidade do rigidbody.```<br/>
**position**&nbsp;&nbsp;&nbsp;&nbsp;```A posição do rigidbody.```<br/>
**pos**&nbsp;&nbsp;&nbsp;&nbsp;```A posição do rigidbody recebe dos eixos x,y e z.```<br/>

## **Funções Públicas**
**AddForce**&nbsp;&nbsp;&nbsp;&nbsp;```Adiciona uma força ao corpo rígido.```<br/>
**SetVelocity**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna a velocidade do rigidbody```<br/>
**CheckCollision**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna se houve colisão com rigidbody com outro objeto.```



