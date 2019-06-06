## **Classe Quaternion**
Estrutura em PhysicsEngine/MathModule

## **Descrição**

Quaternions são usados para representar rotações.

Eles são compactos, não sofrem com a gimbal lock e podem ser facilmente interpolados. A unidade usa internamente Quaternions para representar todas as rotações.

## **Propriedades Estáticas**
**Identity**&nbsp;&nbsp;&nbsp;&nbsp;```A rotação de identidade (Somente leitura).```

## **Propriedades**
**X**&nbsp;&nbsp;&nbsp;&nbsp;```Componente X do Quaternion. Não modifique isso diretamente, a menos que você saiba quaternios de dentro para fora.```<br/>
**Y**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```Componente Y do Quaternion. Não modifique isso diretamente, a menos que você saiba quatérnios de dentro para fora.```<br/>
**Z**&nbsp;&nbsp;&nbsp;&nbsp;```Componente Z do Quaternion. Não modifique isso diretamente, a menos que você saiba quatérnios de dentro para fora.```<br/>
**W**&nbsp;&nbsp;&nbsp;&nbsp;```Componente W do Quaternion. Não modifique diretamente Quaternions.```

## **Construtores**
**Quaternion**&nbsp;&nbsp;&nbsp;&nbsp;```Constrói um novo Quaternion com determinados componentes X, Y, Z, W.```

## **Funções Públicas**
**Equals**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna se dois Quaternions são iguais.```<br/>
**GetHashCode**&nbsp;&nbsp;&nbsp;&nbsp;```Usado para permitir que Quaternions sejam usados como chaves em tabelas de hash.```<br/>
**ToString**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna uma string descrevendo o objeto.```

## **Funções Estáticas**
**Angle**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o ângulo do Quaternion.```<br/>
**DotProduct**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o produto escalar entre duas rotações.```<br/>
**Magnitude**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o comprimento do Quaternion.```<br/>
**Normalize**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna este Quaternion convertido em um com a mesma orientação, mas com uma magnitude de 1.```<br/>
**Lerp**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna uma interpolação linear entre dois Quaternions.```<br/>
**Slerp**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna a interpolação entre dois Quaternions, usando interpolação linear esférica.```<br/>
**Invert**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o Quaternion invertido e normalizado.```<br/>
**Barycentric**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna as coordenadas cartesianas 4D de um ponto especificado em coordenadas baricêntricas em relação a um triângulo 2D.```<br/>
**Logarithm**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o logaritmo natural do Quaternion especificado.```<br/>
**RotationAxis**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna um Quaternion dado uma rotação e um eixo.```<br/>
**RotationYawPitchRoll**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna um Quaternion dado um valor de yaw, pitch e roll.```<br/>
**Squad**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna a interpolação entre quaternions, usando a interpolação quadrangular esférica.```<br/>

## **Operadores**
**operator +**&nbsp;&nbsp;&nbsp;&nbsp;```Soma dois vetores.```<br/>
**operator -**&nbsp;&nbsp;&nbsp;&nbsp;```Subtrai um vetor do outro.```<br/>
<b>operator *</b>&nbsp;&nbsp;&nbsp;&nbsp;```Multiplica um vetor por um escalar.```<br/>
<b>operator /</b>&nbsp;&nbsp;&nbsp;&nbsp;```Divide um vetor por um escalar.```<br/>
<b>operator ==</b>&nbsp;&nbsp;&nbsp;&nbsp;```Retorna verdadeiro se dois vetores forem iguais.```<br/>
<b>operator !=</b>&nbsp;&nbsp;&nbsp;&nbsp;```Retorna verdadeiro se os vetores forem diferentes.```<br/>
