```mermaid
flowchart LR

    %% =========================
    %% FUENTE
    %% =========================
    subgraph Fuente
        Tinaco
    end

    %% =========================
    %% RAMA FRÍA
    %% =========================
    subgraph Agua_Fria
        V_Cierre_1 --> V_Check_1 --> T_5
        Tinaco --> V_Cierre_1
        Tinaco --> FriaCasa
    end

    %% =========================
    %% RAMA SOLAR
    %% =========================
    subgraph Solar
        Tinaco --> V_Cierre_2 --> V_Check_2 --> T_1
        T_1 --> CalentadorSolar
        T_1 --> V_Check_3 --> V_Cierre_3 --> T_2
        CalentadorSolar --> V_Cierre_6 --> T_3
    end

    %% =========================
    %% RECIRCULACION
    %% =========================
    subgraph Recirculacion
        T_2 --> V_Cierre_4 --> T_3
        T_3 --> Bomba --> T_4
        T_4 --> V_Cierre_7
        T_4 --> V_Cierre_8
        V_Cierre_7 --> T_5
    end

    %% =========================
    %% BOILER
    %% =========================
    subgraph Boiler_System
        T_5 --> Boiler
        Boiler --> T_6
    end

    %% =========================
    %% SERVICIOS CALIENTES
    %% =========================
    subgraph Servicios
        V_Cierre_8 --> T_6
        T_6 --> V_Cierre_9 --> Servicios_calientes
        Servicios_calientes --> T_2
    end
