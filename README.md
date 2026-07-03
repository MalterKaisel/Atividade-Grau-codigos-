# Atividade-Grau-codigo

# ===========================
# EXERCÍCIO 1 - Consumo de combustível
# ===========================

distancia = float(input("Digite a distância percorrida (km): "))
litros = float(input("Digite o consumo de combustível (litros): "))

consumo = distancia / litros

print(f"Consumo: {consumo:.2f} km/l")

if consumo <= 10:
    print("O carro não é econômico.")
else:
    print("O carro é econômico.")


# ===========================
# EXERCÍCIO 2 - Energia de Einstein
# ===========================

VELOCIDADE_LUZ = 300000  # km/s

massa = float(input("Digite a massa (kg): "))

energia = massa * (VELOCIDADE_LUZ ** 2)

print(f"Energia: {energia:.2f} joules")


# ===========================
# EXERCÍCIO 3 - Média de quatro números
# ===========================

n1 = float(input("Primeiro número: "))
n2 = float(input("Segundo número: "))
n3 = float(input("Terceiro número: "))
n4 = float(input("Quarto número: "))

media = (n1 + n2 + n3 + n4) / 4

print(f"Média: {media:.2f}")


# ===========================
# EXERCÍCIO 4 - Média de quantidade indefinida de números
# ===========================

soma = 0
quantidade = 0

while True:
    numero = input("Digite um número (ou 'fim' para encerrar): ")

    if numero.lower() == "fim":
        break

    soma += float(numero)
    quantidade += 1

if quantidade > 0:
    media = soma / quantidade
    print(f"Média: {media:.2f}")
else:
    print("Nenhum número foi digitado.")


# ===========================
# EXERCÍCIO 5 - Comissão do vendedor
# ===========================

PRECO_PRODUTO = 45
SALARIO_FIXO = 250

unidades = int(input("Quantidade de produtos vendidos: "))

vendas = unidades * PRECO_PRODUTO

if vendas > 1000:
    comissao = vendas * 0.09
else:
    comissao = vendas * 0.05

salario = SALARIO_FIXO + comissao

print(f"Valor das vendas: R$ {vendas:.2f}")
print(f"Salário final: R$ {salario:.2f}")


# ===========================
# EXERCÍCIO 6 - Potência usando recursão
# ===========================

def potencia(k, n):
    if n == 0:
        return 1
    return k * potencia(k, n - 1)

k = int(input("Digite a base: "))
n = int(input("Digite o expoente: "))

print(f"Resultado: {potencia(k, n)}")


# ===========================
# EXERCÍCIO 7 - Média final da disciplina
# ===========================

nota1 = float(input("Primeira nota: "))
nota2 = float(input("Segunda nota: "))

media = (nota1 + nota2) / 2

print(f"Média final: {media:.2f}")

if media >= 7:
    print("Aluno aprovado.")
else:
    print("Aluno reprovado.")


# ===========================
# EXERCÍCIO 8 - Verificar maioridade
# ===========================

idade = int(input("Digite sua idade: "))

if idade >= 18:
    print("Maior de idade.")
else:
    print("Menor de idade.")


# ===========================
# EXERCÍCIO 9 - Maior entre três números
# ===========================

n1 = int(input("Primeiro número: "))
n2 = int(input("Segundo número: "))
n3 = int(input("Terceiro número: "))

if n1 > n2 and n1 > n3:
    print(f"O maior número é {n1}")
elif n2 > n3:
    print(f"O maior número é {n2}")
else:
    print(f"O maior número é {n3}")


# ===========================
# EXERCÍCIO 10 - Cálculo de bônus
# ===========================

salario = float(input("Digite o salário: "))
tempo = int(input("Tempo de serviço (anos): "))

if tempo >= 5:
    bonus = salario * 0.20
else:
    bonus = salario * 0.10

print(f"Bônus: R$ {bonus:.2f}")
print(f"Salário com bônus: R$ {salario + bonus:.2f}")