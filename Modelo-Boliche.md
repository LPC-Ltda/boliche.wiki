![Modelo Boliche](https://github.com/LPC-Ltda/Capitan/blob/master/Boliche.jpeg)

```
$ rails g scaffold Empleado rut nombre apellido_paterno apellido_materno rol email rol_id:integer:index empresa_id:integer:index usuario_id:integer:index estado creado_por actualizado_por
$ rails g scaffold Rol rol empresa_id:integer:index estado creado_por actualizado_por
$ rails g scaffold Empresa rut razon_social estado creado_por actualizado_por
$ rails g scaffold Zona zona tarifa empresa_id:integer:index estado creado_por actualizado_por
$ rails g scaffold Cliente nombre email direccion telefono zona_id:integer:index usuario_id:integer:index estado creado_por actualizado_por
$ rails g scaffold Registro cliente_id:integer:index empresa_id:integer:index estado creado_por actualizado_por
$ rails g scaffold Pedido hora_pedido:datetime hora_entrega:datetime observacion:text registro_id:integer:index estado creado_por actualizado_por
$ rails g scaffold DetallePedido cantidad:integer observacion:text pedido_id:integer:index producto_id:integer:index estado creado_por actualizado_por
$ rails g scaffold Adicional adicional precio:decimal estado creado_por actualizado_por
$ rails g scaffold Categoria categoria estado creado_por actualizado_por
$ rails g scaffold Producto producto disponibilidad demora_minutos:integer empresa_id:integer:index categoria_id:integer:index estado creado_por actualizado_por
$ rails g scaffold Agregado adicional_id:integer:index detalle_pedido_id:integer:index estado creado_por actualizado_por
$ rails g scaffold Recurso --skip-migration
```

