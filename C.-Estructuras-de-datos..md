# Descripción de las estructuras de datos desarrolladas.
Para el desarrollo de la aplicación, una de sus características nos pide implementar la construcción de arboles binarios para completar oportunamente los challenges, donde se encuentran los siguientes.

# Estructura de datos jerárquicos.
Una base de datos jerárquica es un tipo de sistema de gestión de bases de datos que, como su nombre indica, almacena la información en una estructura jerárquica que enlaza los registros en forma de estructura de árbol (similar a un árbol visto al revés).
## Árbol Binario de Búsqueda.
Un árbol binario de búsqueda también llamado BST, es un tipo particular de árbol binario que presenta una estructura de datos que satisface las siguientes condiciones: El nodo hijo izquierdo debe tener un valor menor a su nodo padre (raíz) y el nodo hijo derecho debe tener un valor mayor a su nodo padre (raíz).

## Árbol AVL.
Un árbol AVL es un tipo especial de árbol binario ideado por los matemáticos rusos **A**delson-**V**elskii y **L**andis. Siendo el primer árbol binario de búsqueda auto balanceable que se realizo.

## Árbol B Tree.
Son arboles que satisfacen las condiciones de un árbol binario de búsqueda, pero con la condición extra de que cada nodo puede poseer más de dos hijos.

## Árbol Splay.
Un árbol Splay cumple con la condición de ser un árbol AVL, con la diferencia de que este implementa el acceder posteriormente a los datos que con mas frecuencia son analizados. Realizando intercambios con la raíz del árbol principal el nodo accedido.

## Código de ejemplo método Insert Arbol Binario de Busqueda

public class BinaryTree{

     public void insert(Object element) {
          this.root = this.insert(element, this.root);
     }
     private Node insert(Object element, Node current) {
          if (current == null){
               return new Node<T>(element, null, null);
          }
          int compareResult = element.compareTo(node.element);
          if (compareResult < 0){
               current.left = this.insert(element, node.left);
          }
          else if (compareResult > 0){
               current.right = this.insert(element, node.right);
          }
          return current;
     }
}

