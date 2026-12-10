CREATE DATABASE posto_combustivel;
USE posto_combustivel;
-- Tabela de Combustíveis
CREATE TABLE combustiveis (
id_combustivel INT AUTO_INCREMENT PRIMARY KEY,
tipo VARCHAR(50) NOT NULL,
preco_litro DECIMAL(10, 2) NOT NULL,
estoque_litros DECIMAL(10, 2) NOT NULL
);
-- Tabela de Abastecimentos (Vendas)
CREATE TABLE abastecimentos (
id_abastecimento INT AUTO_INCREMENT PRIMARY KEY,
data_abastecimento DATE NOT NULL,
placa_veiculo VARCHAR(10) NOT NULL,
litros DECIMAL(10, 2) NOT NULL,
valor_total DECIMAL(10, 2) NOT NULL,
id_combustivel INT,
FOREIGN KEY (id_combustivel) REFERENCES
combustiveis(id_combustivel)
);
-- Inserindo os combustíveis
INSERT INTO combustiveis (tipo, preco_litro, estoque_litros) VALUES
('Gasolina Comum', 5.89, 15000.00),
('Gasolina Aditivada', 6.19, 10000.00),
('Etanol', 3.99, 12000.00),
('Diesel S10', 6.05, 20000.00);

-- Inserindo os registros de abastecimento
INSERT INTO abastecimentos (data_abastecimento, placa_veiculo, litros,
valor_total, id_combustivel) VALUES
('2026-12-01', 'ABC-1234', 40.00, 235.60, 1),
('2026-12-01', 'XYZ-9876', 25.50, 101.75, 3),
('2026-12-02', 'DEF-5678', 150.00, 907.50, 4),
('2026-12-02', 'GHI-4321', 35.00, 216.65, 2),
('2026-12-03', 'JKL-8765', 50.00, 294.50, 1),
('2026-12-03', 'MNO-1122', 12.00, 47.88, 3);
SELECT * FROM combustiveis ORDER BY preco_litro ASC;

SELECT * FROM combustiveis ORDER BY estoque_litros DESC;

SELECT * FROM abastecimentos ORDER BY valor_total DESC;

SELECT placa_veiculo, data_abastecimento, valor_total
FROM abastecimentos
ORDER BY data_abastecimento DESC, valor_total DESC;

SELECT placa_veiculo FROM abastecimentos ORDER BY placa_veiculo
ASC;

SELECT a.placa_veiculo, c.tipo, a.litros, a.valor_total
FROM abastecimentos a
INNER JOIN combustiveis c ON a.id_combustivel = c.id_combustivel
ORDER BY a.litros DESC;
