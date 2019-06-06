# **Classe rb_Collider**
Estrutura em PhysicsEngine/Rigidbody

## **Descrição**

Uma classe base de todos os colidentes.

Se o objeto com o Collider precisar ser movido durante o jogo, você também deve anexar um componente Rigidbody ao objeto. O Rigidbody pode ser configurado para ser cinemático se você não quiser que o objeto tenha interação física com outros objetos.

## **Propriedades Estáticas**
**rb_Colliders**&nbsp;&nbsp;&nbsp;&nbsp;```Uma lista de colisão.```<br/>

## **Propriedades**
**center**&nbsp;&nbsp;&nbsp;&nbsp;```Centro da colisão.```<br/>
**material**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```O Material é usado para ajustar os efeitos de fricção e saltando de objetos em colisão.```<br/>

## **Funções Estáticas**
**CheckCollision**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna e verifica se houve uma colisão do rigidbody com a do outro objeto.```<br/>
**Cut**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna e verifica a colisão no eixos das coordenas x, y e z.```<br/>

## **Funções Virtual**
**GetCenter**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o center.```<br/>
**GetColType**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o type.```<br/>
**GetSize**&nbsp;&nbsp;&nbsp;&nbsp;``` Retorna o valor dos eixos local de x,y e z.```<br/>

## **Funções Públicas**
**GetPhysicsMaterial**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o material.```<br/>



