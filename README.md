# php-atividade-4-DS-II
<?php

// 1. Matriz que simula o banco de dados do estoque
$estoque = [
['id' => 1, 'nome' => 'Notebook', 'qtd' => 8, 'preco' => 3500.00],
['id' => 2, 'nome' => 'Mouse Sem Fio', 'qtd' => 3, 'preco' => 89.90],
['id' => 3, 'nome' => 'Monitor 24"', 'qtd' => 15, 'preco' => 920.00],
['id' => 4, 'nome' => 'Teclado Mecânico', 'qtd' => 0, 'preco' => 250.00],
];

// 2. Função com estrutura de repetição (foreach) para listar os produtos
function exibirEstoque(array $produtos): void {
echo "--- RELATÓRIO DE ESTOQUE ---" . PHP_EOL;

foreach ($produtos as $produto) {
// Uso de condicional para alertar sobre produto esgotado
$status = $produto['qtd'] === 0 ? " ESGOTADO" : "qtd: " . $produto['qtd'];

echo "ID: {$produto['id']} | {$produto['nome']} | {$status} | R$ " .
number_format($produto['preco'], 2, ',', '.') . PHP_EOL;
}

echo "----------------------------" . PHP_EOL . PHP_EOL;
}

// 3. Função com estrutura de repetição (foreach) para calcular o valor total do estoque
function calcularValorTotalEstoque(array $produtos): float {
$valorTotal = 0.0;

foreach ($produtos as $produto) {
$valorTotal += $produto['qtd'] * $produto['preco'];
}

return $valorTotal;
}

// 4. Execução do código e chamada das funções
exibirEstoque($estoque);

$totalGeral = calcularValorTotalEstoque($estoque);
echo "Valor total investido em estoque: R$ " . number_format($totalGeral, 2, ',', '.') . PHP_EOL;
