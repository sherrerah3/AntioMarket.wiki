## Controladores (Views)
- Cada vista debe extender de `base.html`.  
- Todas las rutas deben estar asociadas a una `View`.  

## Modelos
- Cada entidad del negocio debe representarse con un `Model` en Django.  
- Los modelos deben incluir al menos una `id` que los identifique.

## Vistas y Templates
- Todas las páginas deben heredar de `base.html`.  

## Rutas
- Las rutas se definirán en `urls.py` y seguirán un prefijo claro, ejemplo:  
  - `/productos/`  
  - `/vendedores/`  
  - `/carrito/`  