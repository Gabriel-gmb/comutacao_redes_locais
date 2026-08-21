# Comutação em Redes Locais

Atividade acadêmica desenvolvida no âmbito da disciplina de Redes de Computadores/Telecomunicações, com o objetivo de representar e analisar dois modelos de projeto de rede local: a rede comutada (switched network) e a rede de núcleo colapsado (collapsed core network).

## Objetivo

O presente trabalho tem como finalidade demonstrar, por meio de diagramas de topologia, as diferenças estruturais entre uma rede comutada organizada em camadas hierárquicas distintas e uma rede na qual as camadas de distribuição e núcleo são unificadas em um único dispositivo ou nível hierárquico. Busca-se evidenciar como cada modelo organiza a hierarquia de switches, a segmentação da rede e a distribuição do tráfego.

## Diagramas

### Rede Comutada

<img width="2003" height="1564" alt="Diagrama_Comutado (1)" src="https://github.com/user-attachments/assets/d4ffed4f-b983-4c11-8782-45c1b6a6f97a" />

O diagrama apresenta uma topologia hierárquica de três camadas. A conexão com a internet é estabelecida por meio de um roteador com firewall (RT/FW-01), que se conecta a um switch de núcleo (SW-CORE-01, camada de núcleo). O núcleo interliga dois switches de distribuição (SW-DIST-01 e SW-DIST-02, camada de distribuição), cada um responsável por um segmento distinto da rede.

O SW-DIST-01 conecta-se, por meio de um enlace trunk 802.1Q, ao switch de acesso SW-ACC-01 (Sala Grande), ao qual estão associados os PCs da Sala Grande (VLAN 10) e os pontos de acesso wireless AP 01, AP 02 e AP 03 (VLAN 20, com alimentação PoE).

O SW-DIST-02 conecta-se, também por trunk 802.1Q, ao switch de acesso SW-ACC-02 (Salas Menores), responsável pelos PCs das Salas Menores (VLAN 30) e pelos pontos de acesso AP 04 e AP 05 (VLAN 20, com alimentação PoE). O SW-DIST-02 também interliga diretamente um Servidor Local (VLAN 40).

### Rede Colapsada

<img width="2003" height="1356" alt="Diagrama_Colapsado (1)" src="https://github.com/user-attachments/assets/6f64d9a4-7e0b-4993-ba43-56b0c4c5d117" />

O diagrama apresenta a mesma estrutura de rede após a aplicação do modelo de núcleo colapsado. As camadas de núcleo e distribuição, antes representadas por três switches distintos (SW-CORE-01, SW-DIST-01 e SW-DIST-02), são unificadas em um único dispositivo: o SW-CORE-01, atuando simultaneamente como camada 3, núcleo e distribuição.

Esse switch único conecta-se diretamente, por meio de enlaces trunk 802.1Q, aos switches de acesso SW-ACC-01 (Sala Grande) e SW-ACC-02 (Salas Menores), além do Servidor Local (VLAN 40). A camada de acesso permanece inalterada em relação ao modelo anterior, preservando as mesmas VLANs (10, 20, 30 e 40) e os mesmos dispositivos finais.

Essa fusão reduz o número de equipamentos intermediários na rede, simplificando a topologia e o gerenciamento, ao custo de eliminar a redundância proporcionada pela separação física entre núcleo e distribuição.

## VLANs utilizadas

| VLAN | Finalidade |
|------|------------|
| 10 | PCs da Sala Grande |
| 20 | Pontos de acesso wireless (PoE) |
| 30 | PCs das Salas Menores |
| 40 | Servidor Local |

## Conceitos abordados

- Hierarquia de redes locais (camadas de acesso, distribuição e núcleo)
- Comutação (switching) em redes locais
- Segmentação de domínios de colisão e de broadcast
- Vantagens e limitações do modelo de núcleo colapsado em relação ao modelo hierárquico tradicional
- Critérios técnicos para escolha entre os dois modelos, considerando escala, custo, redundância e desempenho
