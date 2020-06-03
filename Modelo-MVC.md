# MVC
A arquitetura MVC (modelo-visão-controlador) é uma arquitetura muito utilizada no desenvolvimento web.
Além destas camadas (mvc), o modelo aceita a inclusão de uma camada de serviço.

## Camada Modelo
O Modelo representa as características das entidades presentes no sistema. Por exemplo, o usuário e suas características, o produto e suas características e assim por diante.

## Camada Visão
A visão mostra ao usuário a interface e opções que ele terá.

## Camada Controlador
O usuário ao selecionar algo na interface (camada visão), o controlador decide como vai tratar a requisição

## Camada Serviço

O serviço e chama o modelo para atender o pedido do usuário.

### Serviço interno
Se o serviço é algo interno e você consegue incluir ele no controlador e/ou no modelo, é ali o lugar mais indicado. 
### Serviço externo
Se o serviço é externo, provavelmente seu controlador vai acessar ele como se fosse um modelo, mesmo que parte da lógica seja feita pelo serviço.