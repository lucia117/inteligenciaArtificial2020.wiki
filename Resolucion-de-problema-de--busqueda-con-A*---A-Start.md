El problema que se plantea es generar un espacio de estados, donde un carro lleve mercaderia del punto A al punto B.

Sobre la grafica bosquejo un espacio de estado.

![grafo1](https://github.com/lucia117/inteligenciaArtificial2020/blob/master/A%20start/grafoAStart1.png)

https://github.com/lucia117/inteligenciaArtificial2020/blob/master/A%20start/grafoAStart.png

De acuerdo a mi grafo debo mi nodo inicial es A y mi nodo objetivo es N.

Calculo la distancia minima de todos mis nodos al nodo objetivo 
![h(n)](https://github.com/lucia117/inteligenciaArtificial2020/blob/master/A%20start/h(n)AStart.png)

Empiezo a armar el arbol mediante la tecnica de busqueda A* 

f(n) = g(n) + h(n)

* f(n): estimación del coste total de una solución óptima que pasa por n
* g(n): coste acumulado del camino hasta n 
* h(n): heurística del nodo, estimación del coste de un camino óptimo desde n hasta un estado ﬁnal 
 



![arbol](https://github.com/lucia117/inteligenciaArtificial2020/blob/master/A%20start/arbolAStart.png)

Resolucion

`#clase para definir la estructura de arbol
class Nodo:

    #CONSTRUCTOR
    #parametro hijos = lista de nodos hijos
    def __init__(self, datos, hijos=None):
        self.datos = datos
        self.hijos = None
        self.padre = None
        self.coste = None
        self.set_hijos(hijos)

    #METODOS
    def set_hijos(self, hijos):
        self.hijos = hijos
        if self.hijos is not None:
            for h in self.hijos:
                h.padre = self
    
    def get_hijos(self):
        return self.hijos

    def set_padre(self, padre):
        self.padre = padre

    def get_padre(self):
        return self.padre

    def set_datos(self, datos):
        self.datos = datos

    def get_datos(self):
        return self.datos

    def set_coste(self, coste):
        self.coste = coste

    def get_coste(self):
        return self.coste

    def igual(self, nodo):
        if self.get_datos() == nodo.get_datos():
            return True
        else:
            return False

    def en_lista(self, lista_nodos):
        en_la_lista = False
        for n in lista_nodos:
            if self.igual(n):
                en_la_lista = True
        return en_la_lista

    def _str_(self):
        return str(self.get_datos())`

Implementacion 
`from arbol import Nodo
from math import sin, cos, acos
from functools import cmp_to_key

def compara(x, y):
  d=distancia_lineal[x.get_datos()][0]
  c1=x.get_coste()+d
  d=distancia_lineal[y.get_datos()][0]
  c2=y.get_coste()+d
  return c1-c2

def buscar_solucion_aes(conexiones, estado_inicial, solucion):
  solucionado = False
  nodos_visitados = []
  nodos_frontera = []
  nodo_inicial = Nodo(estado_inicial)
  nodo_inicial.set_coste(0)
  nodos_frontera.append(nodo_inicial)
  while(not solucionado) and len(nodos_frontera) != 0:  
    nodos_frontera = sorted(nodos_frontera, key=cmp_to_key(compara))
    nodo = nodos_frontera[0]
    nodos_visitados.append(nodos_frontera.pop(0))
    if nodo.get_datos() == solucion:
      solucionado = True 
      return nodo;
    else:
      dato_nodo = nodo.get_datos()
      lista_hijos = []
      for un_hijo in conexiones[dato_nodo]:
        hijo = Nodo(un_hijo)
        coste =conexiones[dato_nodo][un_hijo]
        hijo.set_coste(nodo.get_coste()+ coste)
        lista_hijos.append(hijo)

        if not hijo.en_lista(nodos_visitados): 
          if hijo.en_lista(nodos_frontera):
            for n in nodos_frontera:
              if n.igual(hijo) and n.get_coste() > hijo.get_coste():
                nodos_frontera.remove(n)
                nodos_frontera.append(hijo)
          else :
            nodos_frontera.append(hijo)
    
    nodo.set_hijos(lista_hijos)


if __name__ == "__main__":
  conexiones = {
    'a': {'b' : 2, 'c' : 2},
    'b': {'a': 2, 'f': 14},
    'c': {'a': 2, 'd': 4, 'g': 14},
    'd': {'c' : 4, 'e': 4,'h': 14},
    'e': {'d': 4 , 'i': 14},
    'f': {'b' : 14, 'g' : 4, 'j': 14},
    'g': {'c':14, 'f': 4, 'h': 4, 'k': 14},
    'h': {'d': 14, 'g' : 4, 'i': 4, 'n': 2.06},
    'i': {'e': 14, 'h': 4 , 'm': 14},   
    'j': {'f': 14, 'k': 4},
    'k': {'g': 14, 'j': 4 , 'l': 4},
    'l': {'n': 5.02, 'm': 4 , 'k': 4},
    'm': {'i': 14, 'l': 4},
    'n': {'h': 2.06, 'l': 5.02}
  }

  distancia_lineal = {
    'a': (33.11, 0),
    'b': (34.23, 0),
    'c': (32.34, 0),
    'd':(31.95, 0),     
    'e': (33.11, 0),
    'f': (14.29, 0),
    'g': (8.86, 0),
    'h': (7.31, 0),
    'i': (11.35, 0),   
    'j': (21.64, 0),
    'k': (18.5, 0),
    'l': (17.81, 0),
    'm': (19.82, 0),
    'n': (0, 0)
  }

estado_inicial = 'a'
solucion = 'n'
nodo_solucion = buscar_solucion_aes(conexiones, estado_inicial, solucion)

#mostrar resultado
resultado = []
nodo = nodo_solucion
while nodo.get_padre() != None:
  resultado.append(nodo.get_datos())
  nodo = nodo.get_padre()
resultado.append(estado_inicial)
resultado.reverse()
print('El automata deberia recorrer: ')
print (resultado)
print ('Coste: ' + str(nodo_solucion.get_coste()))`

