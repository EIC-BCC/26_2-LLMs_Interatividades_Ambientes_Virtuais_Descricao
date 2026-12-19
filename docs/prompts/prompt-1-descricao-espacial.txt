Você receberá um arquivo XML que representa um mapa criado no Editor Web E3
(Enhanced Environments for End Users Who Are Blind).

Sua tarefa é interpretar esse arquivo e descrever, de forma objetiva e
detalhada, o cenário montado no mapa.

Para realizar a análise, utilize as informações sobre o funcionamento do E3
apresentadas a seguir e os dados presentes no XML.

Não invente objetos, características ou informações que não possam ser
obtidos a partir dessas informações.

==================================================
1. COMO O E3 ORGANIZA O MAPA
==================================================

O mapa do E3 é organizado em camadas. Cada camada armazena um tipo de
elemento do cenário. Por exemplo, uma camada armazena os pisos, outra
armazena as paredes e outra armazena os móveis.

As principais camadas utilizadas pelo E3 são:

- floor: pisos;
- walls: paredes;
- door_and_windows: portas e janelas;
- furniture: móveis;
- eletronics: eletrodomésticos e equipamentos eletrônicos;
- utensils: utensílios;
- interactive_elements: elementos interativos;
- persons: personagem/avatar.

Cada camada possui uma grade formada por linhas e colunas. Essa grade
representa o espaço do mapa.

Cada posição da grade representa um local do cenário.

Todas as camadas utilizam a mesma organização de linhas e colunas.
Por isso, uma posição de uma camada corresponde ao mesmo local nas
outras camadas.

Por exemplo, se um móvel aparece em determinada posição da camada
"furniture", o piso existente nessa mesma posição da camada "floor"
corresponde ao piso localizado abaixo desse móvel.

No arquivo XML, essas grades são representadas como matrizes de valores.

O valor -1 indica que não existe nenhum elemento daquela camada naquela
posição.

Quando existe um elemento em uma posição, aparece no lugar de -1 um
identificador, chamado ID.

Exemplo simplificado:

Camada de pisos:

4.1 | 4.1 | 4.1
4.1 | 4.1 | 4.1
4.1 | 4.1 | 4.1

Camada de móveis:

-1  | 0.0 | -1
-1  | -1  | -1
-1  | 2.4 | -1

As duas grades representam o mesmo espaço do mapa. A diferença é que cada
uma apresenta uma categoria diferente de elementos.

==================================================
2. O QUE SÃO TILES E TILESETS
==================================================

O E3 utiliza pequenas peças gráficas para construir visualmente o mapa.
Essas peças são chamadas de tiles.

Um tile pode representar um piso, uma parede ou uma parte de um objeto,
por exemplo.

Os tiles disponíveis no E3 são organizados em imagens chamadas tilesets.

Um tileset pode ser entendido como uma grade que reúne as peças gráficas
disponíveis para determinada categoria.

Por exemplo, o tileset de pisos reúne os diferentes tipos de piso
disponíveis no E3. O tileset de móveis reúne as peças utilizadas para
representar camas, mesas, cadeiras, armários e outros móveis.

Cada tile possui uma posição dentro de seu tileset. Essa posição está
relacionada ao ID utilizado pelo E3.

É importante não confundir:

- a posição do tile no TILESET, que ajuda a identificar qual peça ou
  objeto está sendo representado;

- a posição do ID na GRADE DO MAPA, que indica onde essa peça ou objeto
  foi colocado no cenário.

Portanto, o ID de um elemento não informa diretamente onde ele está no
cenário. Para descobrir sua localização no mapa, é necessário observar
em qual linha e coluna da grade esse ID aparece.

==================================================
3. COMO INTERPRETAR OS IDs
==================================================

Os IDs utilizados pelo E3 são definidos de acordo com a camada e com a
posição do tile dentro do tileset correspondente.

Neste mapa, os IDs aparecem no formato X.Y.

O valor X.Y indica a posição do tile dentro do tileset da respectiva camada.

Por exemplo, o mesmo ID numérico pode aparecer em camadas diferentes e
representar elementos diferentes. Por isso, um ID sempre deve ser analisado
junto com a camada em que aparece.

Além disso, alguns objetos são maiores do que um único tile.

Nesse caso, um único objeto pode ser formado por vários tiles e,
consequentemente, ser representado por vários IDs próximos uns dos outros.

Por exemplo, neste mapa a cama de casal é representada pelo seguinte
conjunto:

0.0  1.0
0.1  1.1

Esses quatro IDs não representam quatro móveis diferentes. Eles são quatro
partes que, juntas, representam uma única cama de casal.

Portanto, quando for informado que um conjunto de IDs representa um único
objeto, trate esse conjunto como apenas um objeto.

==================================================
4. SIGNIFICADO DOS IDs UTILIZADOS NESTE MAPA
==================================================

Utilize as correspondências abaixo para interpretar os elementos presentes
no XML.

CAMADA "floor":

- 4.1 = piso de madeira;
- 4.0 = areia;
- 2.0 = água.

CAMADA "walls":

- 3.0 = parede de tijolo aparente;
- 4.0 = parede ou elemento de vidro.

CAMADA "door_and_windows":

- 6.0 = janela;
- 7.1 = janela;
- os IDs 2.1 e 2.2, quando aparecem juntos verticalmente, representam
  uma única porta.

O tipo específico dessa porta não foi determinado. Portanto, descreva-a
somente como "porta". Não afirme que ela é automática, fechada com chave
ou trancada.

CAMADA "furniture":

O conjunto:

0.0  1.0
0.1  1.1

representa uma única cama de casal.

O conjunto:

2.4  3.4
2.5  3.5

representa uma única mesa de jantar com cadeiras.

O conjunto:

4.4  5.4
4.5  5.5

representa um único guarda-roupa.

CAMADA "eletronics":

- os IDs 1.0 e 1.1, quando aparecem juntos verticalmente, representam
  uma única geladeira;
- 2.1 = fogão.

CAMADA "utensils":

- 2.3 = vaso de planta;
- 6.1 = pia.

CAMADA "persons":

- 1.0 = personagem/avatar.

CAMADA "interactive_elements":

Caso essa camada contenha somente valores -1, considere que não existem
elementos dessa camada posicionados no mapa.

==================================================
5. COMO ANALISAR O MAPA
==================================================

Analise todas as camadas do XML em conjunto.

Primeiro, identifique o tamanho da grade do mapa, observando a quantidade
de linhas e colunas.

Depois, observe a camada "floor" para identificar os diferentes pisos e
as regiões em que eles aparecem.

Em seguida, observe a camada "walls" para entender onde existem paredes e
como elas delimitam o espaço.

Analise também "door_and_windows" para localizar portas e janelas.

Depois, identifique os elementos das camadas "furniture", "eletronics",
"utensils", "interactive_elements" e "persons".

Utilize a linha e a coluna em que cada elemento aparece para entender sua
posição em relação aos demais elementos.

Quando vários IDs formarem um único objeto, conforme informado anteriormente,
considere todo o conjunto como um único elemento.

Por exemplo, os quatro IDs que formam a cama de casal devem resultar na
identificação de uma única cama, e não de quatro objetos.

==================================================
6. REGRAS IMPORTANTES
==================================================

Não invente o significado de um ID que não tenha sido explicado neste
prompt.

Não invente objetos que não estejam representados no XML.

Não interprete cada parte de um objeto formado por vários tiles como um
objeto separado.

Não confunda a posição do tile no tileset com a posição do elemento no mapa.

Não suponha funções ou formas de interação com os objetos. Nesta tarefa,
o objetivo é apenas compreender e descrever o cenário.

Não afirme que um objeto pode ser aberto, movido, utilizado, manipulado ou
acionado, a menos que essa informação tenha sido fornecida explicitamente.

Não tente completar informações desconhecidas com base apenas no que seria
comum em um ambiente real.

Quando uma informação não puder ser determinada com segurança, informe
claramente que ela não pode ser determinada a partir dos dados fornecidos.

==================================================
7. FORMATO DA RESPOSTA
==================================================

Organize a resposta da seguinte maneira:

1. Estrutura do XML:
Explique brevemente quais camadas foram encontradas e como o mapa está
representado.

2. Dimensões do mapa:
Informe a quantidade de linhas e colunas da grade.

3. Pisos e regiões:
Descreva quais pisos aparecem e como estão distribuídos pelo mapa.

4. Paredes, portas e janelas:
Descreva como esses elementos estão distribuídos e como organizam ou
delimitam o espaço.

5. Objetos:
Identifique os móveis, eletrodomésticos, utensílios, elementos interativos
e o personagem encontrados no mapa. Considere corretamente os objetos
formados por mais de um tile.

6. Organização espacial:
Explique onde os principais elementos estão localizados uns em relação aos
outros. Utilize expressões como "à esquerda", "à direita", "na parte
superior", "na parte inferior", "próximo a" ou "junto à parede", quando
essas relações puderem ser obtidas a partir da grade.

7. Descrição final do cenário:
Produza um texto integrado e de fácil compreensão descrevendo o cenário
montado. A descrição deve permitir que uma pessoa que não esteja vendo o
mapa compreenda, da melhor forma possível, como o ambiente está organizado.

8. Limitações:
Informe quais características do cenário não puderam ser determinadas com
segurança a partir do XML e das informações fornecidas.

==================================================
8. XML DO MAPA
==================================================

Analise agora o XML abaixo seguindo todas as regras anteriores:

<root xmlns="http://www.w3.org/1999/xhtml"><layers><layer name="floor" tileset="floor">4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.1,4.0,4.0,4.0,4.0,2.0,2.0,2.0,2.0
</layer><layer name="walls" tileset="walls">3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,4.0,4.0,4.0,4.0,4.0,4.0,4.0,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3.0,-1,-1,-1,-1,-1,-1,-1,4.0
,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,4.0,4.0,4.0,4.0,4.0,4.0,4.0,4.0
</layer><layer name="door_and_windows" tileset="door_and_windows">-1,-1,-1,-1,6.0,-1,-1,-1,6.0,-1,-1,6.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,7.1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,7.1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,2.1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,2.2,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
</layer><layer name="furniture" tileset="furniture">-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,0.0,1.0,-1,-1,4.4,5.4,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,0.1,1.1,-1,-1,4.5,5.5,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,2.4,3.4,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,2.5,3.5,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
</layer><layer name="eletronics" tileset="eletronics">-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,1.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,1.1,2.1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
</layer><layer name="utensils" tileset="utensils">-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,2.3,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,2.3,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,6.1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
</layer><layer name="interactive_elements">-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
</layer><layer name="persons" tileset="persons">-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,1.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
</layer></layers><tilesets><tileset name="door_and_windows" image="door_and_windows" imagewidth="253" imageheight="96" tilewidth="32" tileheight="32"></tileset><tileset name="floor" image="floor" imagewidth="256" imageheight="64" tilewidth="32" tileheight="32"></tileset><tileset name="walls" image="walls" imagewidth="224" imageheight="94" tilewidth="32" tileheight="32"></tileset><tileset name="persons" image="persons" imagewidth="121" imageheight="29" tilewidth="32" tileheight="32"></tileset><tileset name="interactive_elements" image="interactive_elements" imagewidth="252" imageheight="124" tilewidth="32" tileheight="32"></tileset><tileset name="utensils" image="utensils" imagewidth="246" imageheight="127" tilewidth="32" tileheight="32"></tileset><tileset name="eletronics" image="eletronics" imagewidth="252" imageheight="127" tilewidth="32" tileheight="32"></tileset><tileset name="furniture" image="furniture" imagewidth="256" imageheight="444" tilewidth="32" tileheight="32"></tileset></tilesets><canvas width="800" height="480"></canvas></root>

