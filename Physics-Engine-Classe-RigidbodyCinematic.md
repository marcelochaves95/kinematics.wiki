# **Classe RigidbodyCinematic**
Estrutura em PhysicsEngine/Rigidbody

## **Descrição**

Controla se a física afeta o corpo rígido.

Se isKinematic estiver habilitado, forças, colisões ou articulações não afetarão mais o rigidbody. O rigidbody estará sob controle total de animação ou controle de script, alterando transform.position. Corpos cinemáticos também afetam o movimento de outros corpos rígidos através de colisões ou articulações. Por exemplo. pode conectar um corpo rígido cinemático a um corpo rígido normal com uma junta e o corpo rígido será restringido com o movimento do corpo cinemático. Os corpos rígidos cinemáticos são também particularmente úteis para fazer personagens que são normalmente dirigidos por uma animação, mas em certos eventos podem ser rapidamente transformados em um ragdoll ao definir isKinematic como false.