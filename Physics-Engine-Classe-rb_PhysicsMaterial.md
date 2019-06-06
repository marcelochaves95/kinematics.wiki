# **Classe rb_PhysicsMaterial**
Estrutura em PhysicsEngine/Rigidbody

## **Descrição**

O Material Físico é usado para ajustar os efeitos de fricção e saltando de objetos em colisão.

## **Propriedades**
**ue**&nbsp;&nbsp;&nbsp;&nbsp;```O atrito usado quando já está se movendo. Geralmente um valor de 0 a 1. Um valor de zero parece gelo, um valor de 1 fará com que ele pare rapidamente, a menos que muita força ou gravidade empurre o objeto.```<br/>
**uc**&nbsp;&nbsp;&nbsp;&nbsp;```O atrito usado quando um objeto está parado em uma superfície. Geralmente, um valor de 0 a 1. Um valor de zero parece gelo, um valor de 1 tornará muito difícil mover o objeto.```<br/>

## **Funções Estáticas**
**CalculateFriction**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o valor do calculo do atrito.```<br/>