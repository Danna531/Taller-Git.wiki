Wiki - EcoCoffee

Sobre el proyecto
Sistema de gestión de pedidos e inventario para una cafetería, desarrollado como parte del taller de Control de Versiones con Git y GitHub.

Decisiones de diseño
- Se optó por mantener los archivos .java en la raíz del proyecto por su tamaño reducido (4 clases), evitando una jerarquía de carpetas innecesaria.
- Los descuentos (por porcentaje fijo y por volumen) se implementaron como métodos separados en la clase Pedido para mantener responsabilidades claras.
- La validación de precios no negativos se aplicó tanto en el constructor como en el setter de Producto, para evitar estados inválidos del objeto en cualquier punto del ciclo de vida.

Enlaces útiles
- [README del proyecto](https://github.com/Danna531/Taller-Git/blob/main/README.md) 