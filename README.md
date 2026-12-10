create database posto_combustivel;
use posto_combustivel;

--Tabela de Combustíveis
    create table combustiveis(
    id_combustivel INT AUTO_INCREMENT PRIMARY KEY,
    tipo VARCHAR(50)NOT NULL,
    preco_litro DECIMAL(10,2)NOT NULL,
    estoque_litros DECIMAL(10,2) NOT NULL);


--Tabela de Abastecimentos (Vendas)
      create table abastecimentos(
      id_abastecimento INT AUTO_INCREMENT PRIMARY KEY,
      data_abastecimento DATE NOT NULL,
      placa_veiculo VARCHAR(10) NOT NULL,
      litros DECIMAL(10,2) NOT NULL,
      valor_total DECIMAL(10,2) NOT NULL,
      id_combustivel INT,
      FOREIGN KEY (id_combustivel)REFERENCES combustiveis(id_combustivel));


INSERT INTO combustiveis(tipo,preco_litro,estoque_litros)VAlUES
    ('Gasolina Comum',5.89,15000.00),
    ('Gasolina Aditivada',6,19,10000.00),
    ('Etano', 3.99, 12000.00),
    ('Diesel S10',6.05,20000.00);


INSERT INTO abastecimentos(data_abastecimento,placa_veiculos,litros,valor_total,id_combustivel)VALUES
    ('2026-12-01','ABC-1234',40.00,235.60,1),
    ('2026-12-01','XYZ-9876',25.50,101.75,3),
    ('2026-12-02','DEF-5678',150.00,907.50,4),
    ('2026-12-02','GHI-4321',40.00,235.60,2),
    ('2026-12-03','JKL-8765',50.00,294.50,1),
    ('2026-12-03','MNO-1122',12.00,47.88,3);
