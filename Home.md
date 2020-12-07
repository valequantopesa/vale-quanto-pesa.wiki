Welcome to the vale-quanto-pesa wiki!

## Ex.
usando o postman vá até post > body > raw
url para o post = http://127.0.0.1:8000/novo/produto/
```json
{
    "nome_alimento": "Leite de vaca",
    "ingredientes": ["Vaca"],
    "etapas": {
        "etapa_1": "Síntese do leite",
        "etapa_2": "Ejeção do leite",
		"etapa_3": "Ordenha da vaca"
    },
    "origem": {
        "animal": true
    },
    "dependencias": {
    },
    "similares": {
    },
    "producao": {
        "natural": true
    },
    "embalagem": {
    },
    "conservacao": {
    },
    "valores": {
    },
	"fontes": ["Embrapa"]
}


modelo:
{
    "nome_alimento": "Leite de vaca",
    "ingredientes": ["Vaca"],
    "etapas": {
        "etapa_1": "Síntese do leite",
        "etapa_2": "Ejeção do leite",
		"etapa_3": "Ordenha da vaca"
    },
    "origem": {
        "animal": true,
        "vegetal": null,
        "mineral": null
    },
    "dependencias": {
        "produdo": 1
    },
    "similares": {
        "produto": 1
    },
    "producao": {
        "industrializado": null,
        "natural": null,
        "indefinido": null
    },
    "embalagem": {
        "plastico": null,
        "papel": null
    },
    "conservacao": {
        "baixa_temperatura": null,
        "temperatura_ambiente": null
    },
    "valores": {
        "valor_medio_vendido": null,
        "valor_baseado_em_produtos": null
    },
	"fontes": ["Embrapa"]
}
´´´