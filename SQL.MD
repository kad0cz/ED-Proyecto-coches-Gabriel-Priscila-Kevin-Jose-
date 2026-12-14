DROP DATABASE IF exists PROYECTO_COCHES;
CREATE DATABASE  PROYECTO_COCHES;
USE   PROYECTO_COCHES;
CREATE TABLE CLIENTE (
    Cod_cliente VARCHAR(10) NOT NULL,
    Nombre VARCHAR(50) NOT NULL,
    DNI VARCHAR(9) NOT NULL,
    Direccion VARCHAR(60),
    Telefono VARCHAR(15),
    PRIMARY KEY (Cod_cliente),
    UNIQUE (DNI)
) ENGINE = InnoDB;

CREATE TABLE VEHICULOS (
    Cod_vehiculo INT NOT NULL,
    Cod_cliente VARCHAR(10) NOT NULL,
    Cod_tipo_vehiculo VARCHAR(10),
    Fecha_fabricacion DATE,
    Precio DECIMAL(10,2),
    PRIMARY KEY (Cod_vehiculo),
    CONSTRAINT fk_vehiculo_cliente
        FOREIGN KEY (Cod_cliente) REFERENCES CLIENTE(Cod_cliente)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
) ENGINE = InnoDB;

CREATE TABLE MECANICO (
Cod_mecanico INT NOT NULL,
PRIMARY KEY(Cod_mecanico),
Especialidad VARCHAR(40),
Cod_vehiculo INT,
CONSTRAINT fk_mecanico_vehiculo
FOREIGN KEY (Cod_vehiculo) REFERENCES VEHICULOS(Cod_vehiculo)
) ENGINE = InnoDB;
