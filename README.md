# 💡 Lumina Context: Otimização de Iluminação para Bem-Estar no Trabalho

**Link da Simulação:** [[Wokwi](https://wokwi.com/projects/448192963288103937)]

## 1. Cenário de Uso e Problema Abordado

Esta solução endereça o tema de **bem-estar no trabalho** em **ambientes híbridos**. O objetivo é monitorar a luminosidade do ambiente para garantir condições de trabalho otimizadas e sustentáveis.

## 2. Arquitetura Proposta (ESP32 e FIWARE)

1.  **Dispositivo (ESP32 Simulado):** Simula a leitura de um sensor de luz.
2.  **Contextualização:** Se a luz ambiente simulada for muito alta, ele envia o status **"LED LIGADO"** (indicando que a luz artificial **não** é necessária). Se a luz ambiente for baixa, envia **"LED DESLIGADO"** (indicando que a luz artificial **é** necessária).
3.  **Gestão de Contexto (FIWARE):** O estado de iluminação é enviado e mantido no **Orion Context Broker**.

## 3. Evidências da Integração com o FIWARE

A seguir, a evidência de que a Entidade de Contexto foi criada e é atualizada pelo simulador.


```json
{
    "contextResponses": [
        {
            "contextElement": {
                "attributes": [
                    {
                        "name": "status_iluminacao",
                        "type": "Text",
                        "value": "LED DESLIGADO"
                    },
                    {
                        "name": "luminosidade_bruta",
                        "type": "Number",
                        "value": 13
                    }
                ],
                "id": "urn:ngsi-ld:ZonaTrabalho:001",
                "isPattern": false,
                "type": "ZonaTrabalho"
            },
            "statusCode": {
                "code": "200",
                "reasonPhrase": "OK"
            }
        }
    ]
}
```
