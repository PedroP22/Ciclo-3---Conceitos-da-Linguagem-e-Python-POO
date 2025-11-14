import tkinter as tk
from tkinter import messagebox

def calcular_imc():
    try:
        altura_cm = float(entrada_altura.get())
        peso = float(entrada_peso.get())
        altura_m = altura_cm / 100
        imc = peso / (altura_m ** 2)

        if imc < 18.5:
            status = "Abaixo do peso"
        elif imc < 24.9:
            status = "Peso normal"
        elif imc < 29.9:
            status = "Sobrepeso"
        elif imc < 34.9:
            status = "Obesidade grau I"
        elif imc < 39.9:
            status = "Obesidade grau II"
        else:
            status = "Obesidade grau III"

        resultado.config(text=f"IMC: {imc:.2f}\nClassificação: {status}")
    except ValueError:
        messagebox.showerror("Erro", "Por favor, insira valores válidos.")

def reiniciar():
    entrada_nome.delete(0, tk.END)
    entrada_endereco.delete(0, tk.END)
    entrada_altura.delete(0, tk.END)
    entrada_peso.delete(0, tk.END)
    resultado.config(text="")

def sair():
    janela.destroy()

janela = tk.Tk()
janela.title("Cálculo do IMC - Índice de Massa Corporal")

tk.Label(janela, text="Nome do Paciente:").grid(row=0, column=0, sticky="w")
entrada_nome = tk.Entry(janela, width=40)
entrada_nome.grid(row=0, column=1)

tk.Label(janela, text="Endereço Completo:").grid(row=1, column=0, sticky="w")
entrada_endereco = tk.Entry(janela, width=40)
entrada_endereco.grid(row=1, column=1)

tk.Label(janela, text="Altura (cm):").grid(row=2, column=0, sticky="w")
entrada_altura = tk.Entry(janela)
entrada_altura.grid(row=2, column=1)

tk.Label(janela, text="Peso (Kg):").grid(row=3, column=0, sticky="w")
entrada_peso = tk.Entry(janela)
entrada_peso.grid(row=3, column=1)

resultado = tk.Label(janela, text="", bg="white", width=40, height=4, relief="sunken")
resultado.grid(row=4, column=0, columnspan=2, pady=10)

tk.Button(janela, text="Calcular", command=calcular_imc).grid(row=5, column=0)
tk.Button(janela, text="Reiniciar", command=reiniciar).grid(row=5, column=1)
tk.Button(janela, text="Sair", command=sair).grid(row=6, column=0, columnspan=2)

janela.mainloop()
