flowchart LR
    Red --> Cisterna
    Cisterna --> Presurizador
    Presurizador --> Fria
    Fria --> ConsumosFrias
    Fria --> Boiler
    Boiler --> Caliente
    Caliente --> ConsumosCalientes
    Caliente --> Retorno
    Retorno --> BombaRecirc
    BombaRecirc --> Boiler