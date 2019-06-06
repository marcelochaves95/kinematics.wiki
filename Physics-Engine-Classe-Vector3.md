# **Classe Vector3**
Estrutura em PhysicsEngine/MathModule

## **Descrição**

Representação de vetores e pontos 3D.

Essa estrutura é usada em toda a Unity para passar posições 3D e direções ao redor. Também contém funções para executar operações vetoriais comuns.

## **Propriedades Estáticas**
**Back**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector3(0, 0, -1).```<br/>
**Down**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector3(0, -1, 0).```<br/>
**Forward**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector3(0, 0, 1).```<br/>
**Left**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector3(-1, 0, 0).```<br/>
**One**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector3(1, 1, 1).```<br/>
**Right**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector3(1, 0, 0).```<br/>
**Up**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector3(0, 1, 0).```<br/>
**Zero**&nbsp;&nbsp;&nbsp;&nbsp;```Abreviação para escrever Vector3 (0, 0, 0).```<br/>

## **Propriedades**
**X**&nbsp;&nbsp;&nbsp;&nbsp;```Componente X do vetor.```<br/>
**Y**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```Componente Y do vetor.```<br/>
**Z**&nbsp;&nbsp;&nbsp;&nbsp;```Componente Z do vetor.```<br/>

## **Método Construtores**
**Vector3**&nbsp;&nbsp;&nbsp;&nbsp;```Cria um novo vetor com determinados componentes x, y, z.```<br/>

## **Funções Públicas**
**Equals**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna verdadeiro se dois vetores forem iguais.```<br/>
**GetHashCode**&nbsp;&nbsp;&nbsp;&nbsp;```Usado para permitir que Vector3 sejam usados como chaves em tabelas de hash.```<br/>
**ToString**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna uma string descrevendo o objeto.```<br/>

## **Funções Estáticas**
**Barycentric**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna as coordenadas cartesianas 3D de um ponto especificado em coordenadas baricêntricas em relação a um triângulo 3D.```<br/>
**CatmullRom**&nbsp;&nbsp;&nbsp;&nbsp;```Executa uma interpolação Catmull-Rom usando as posições especificadas.```<br/>
**Clamp**&nbsp;&nbsp;&nbsp;&nbsp;```Restringe um valor para estar dentro de um intervalo especificado.```<br/>
**DotProduct**&nbsp;&nbsp;&nbsp;&nbsp;```Calcula o produto escalar de dois vetores.```<br/>
**CrossProduct**&nbsp;&nbsp;&nbsp;&nbsp;```Calcula o produto vetorial de dois vetores.```<br/>
**Distance**&nbsp;&nbsp;&nbsp;&nbsp;```Calcula a distância entre dois vetores.```<br/>
**Hermite**&nbsp;&nbsp;&nbsp;&nbsp;```Executa uma interpolação splite Hermite.```<br/>
**Lerp**&nbsp;&nbsp;&nbsp;&nbsp;```Interpolação linear entre dois vetores.```<br/>
**Magnitude**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna verdadeiro se o vetor dado for exatamente igual a esse vetor.```<br/>
**Normalize**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna este vetor ter uma magnitude de 1.```<br/>
**SmoothStep**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna a interpolação cúbica dos dois vetores.```<br/>
**Max**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna um vetor contendo os maiores componentes dos vetores de origem.```<br/>
**Min**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna um vetor contendo os menores componentes dos vetores especificados.```<br/>
**Reflect**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o reflexo de um vetor em uma superfície que possui a normal especificada.```<br/>
**Refract**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna a fração de um vetor de uma superfície que tem o normal e o índice especificados.```<br/>
**Transform**&nbsp;&nbsp;&nbsp;&nbsp;```Retorna o transforma de um vetor 3D pela rotação dada.```<br/>

## **Operadores**
**operator +**&nbsp;&nbsp;&nbsp;&nbsp;```Soma dois Quaternion.```<br/>
**operator -**&nbsp;&nbsp;&nbsp;&nbsp;```Subtrai um Quaternion do outro.```<br/>
<b>operator *</b>&nbsp;&nbsp;&nbsp;&nbsp;```Multiplica um Quaternion por um escalar.```<br/>
<b>operator /</b>&nbsp;&nbsp;&nbsp;&nbsp;```Divide um Quaternion por um escalar.```<br/>
<b>operator ==</b>&nbsp;&nbsp;&nbsp;&nbsp;```Retorna verdadeiro se dois Quaternion forem iguais.```<br/>
<b>operator !=</b>&nbsp;&nbsp;&nbsp;&nbsp;```Retorna verdadeiro se os Quaternion forem diferentes.```<br/>
