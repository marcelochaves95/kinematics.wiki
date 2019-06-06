## **Classe Vector4**
Estrutura em PhysicsEngine/MathModule

## **Descrição**

Representação de vetores de quatro dimensões.

Esta estrutura é usada em alguns lugares para representar quatro vetores componentes (por exemplo, tangentes de malha, parâmetros para shaders). Na maioria dos outros casos, um Vector3 é usado.

## **Propriedades Estáticas**
**UnitX**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector4(1, 0, 0, 0).```<br/>
**UnitY**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector4(0, 1, 0, 0).```<br/>
**UnitZ**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector4(0, 0, 1, 0).```<br/>
**UnitW**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector4(0, 0, 0, 1).```<br/>
**One**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector4(1, 1, 1, 1).```<br/>
**Zero**&nbsp;&nbsp;&nbsp;&nbsp;```Shorthand for writing Vector4(0, 0, 0, 0).```<br/>

## **Propriedades**
**X**&nbsp;&nbsp;&nbsp;&nbsp;```Componente X do vetor.```<br/>
**Y**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```Componente Y do vetor.```<br/>
**Z**&nbsp;&nbsp;&nbsp;&nbsp;```Componente Z do vetor.```<br/>
**W**&nbsp;&nbsp;&nbsp;&nbsp;```Componente W do vetor.```

## **Construtores**
**Quaternion**&nbsp;&nbsp;&nbsp;&nbsp;```Cria um novo vetor com determinados componentes X, Y, Z, W.```

## **Funções Públicas**
**Equals**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna verdadeiro se o vetor dado for exatamente igual a esse vetor.```<br/>
**GetHashCode**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna um código hash para esta instância.```<br/>
**ToString**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna uma string descrevendo o objeto.```

## **Funções Estáticas**
**Barycentric**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna um contendo as coordenadas cartesianas 4D de um ponto especificado em coordenadas baricêntricas em relação a um triângulo 4D.```<br/>
**CatmullRom**&nbsp;&nbsp;&nbsp;&nbsp;```Executa uma interpolação Catmull-Rom usando as posições especificadas.```<br/>
**Clamp**&nbsp;&nbsp;&nbsp;&nbsp;```Restringe um valor para estar dentro de um intervalo especificado.```<br/>
**DotProduct**&nbsp;&nbsp;&nbsp;&nbsp;```Calcula o produto escalar de dois vetores.```<br/>
**Distance**&nbsp;&nbsp;&nbsp;&nbsp;```Calcula a distância entre dois vetores.```<br/>
**Hermite**&nbsp;&nbsp;&nbsp;&nbsp;```Executa uma interpolação splite Hermite.```<br/>
**Lerp**&nbsp;&nbsp;&nbsp;&nbsp;```Interpolação linear entre dois vetores.```<br/>
**Magnitude**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o cálculo do comprimento do vetor.```<br/>
**Normalize**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna a conversão do vetor em um vetor unitário```<br/>
**Max**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna um vetor contendo os maiores componentes dos vetores de origem.```<br/>
**Min**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna um vetor contendo os menores componentes dos vetores especificados.```<br/>
**Transform**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o Transform um vetor 4D pela rotação dada.```<br/>

## **Operadores**
**operator +**&nbsp;&nbsp;&nbsp;&nbsp;```Soma dois Quaternion.```<br/>
**operator -**&nbsp;&nbsp;&nbsp;&nbsp;```Subtrai um Quaternion do outro.```<br/>
<b>operator *</b>&nbsp;&nbsp;&nbsp;&nbsp;```Multiplica um Quaternion por um escalar.```<br/>
<b>operator /</b>&nbsp;&nbsp;&nbsp;&nbsp;```Divide um Quaternion por um escalar.```<br/>
<b>operator ==</b>&nbsp;&nbsp;&nbsp;&nbsp;```Retorna verdadeiro se dois Quaternion forem iguais.```<br/>
<b>operator !=</b>&nbsp;&nbsp;&nbsp;&nbsp;```Retorna verdadeiro se os Quaternion forem diferentes.```<br/>

