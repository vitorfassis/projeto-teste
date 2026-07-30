# Projeto teste

## Vitor

Meu primeiro projeto

# Anhembi Morumbi

#Projeto pedagios 


Preco_carro = 8.50
Preco_caminhao = 20.0
Preco_carreta = 40.0


print("quantidade de Carro:")
quantidade1 = int(input("Carro:"))

print("quantidade de Caminhao:")
quantidade2 = int(input("Caminhao:"))

print("quantidade de Carreta:")
quantidade3 = int(input("Carreta:"))

total_carro = Preco_carro * quantidade1
total_caminhao = Preco_caminhao * quantidade2
total_carreta = Preco_carreta * quantidade3 

Valor_total = total_carro + total_caminhao + total_carreta

print(f" {quantidade1}x R$ {Preco_carro:.2f} = R$ {total_carro:.2f}")
print(f" {quantidade2}x R$ {Preco_caminhao:.2f} = R$ {total_caminhao:.2f}")
print(f" {quantidade3}x R$ {Preco_carreta:.2f} = R$ {total_carreta:.2f}")
print(f"VALOR TOTAL da COMPRA : R$ {Valor_total:.2f}")
