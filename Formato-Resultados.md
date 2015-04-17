# Formato esperado para los resultados de la votación
```json
{
	"resultados": {
		"votosEmitidos": {
			"grupoA": 4250,
			"grupoB": 816,
			"grupoC": 98416,
			"grupoD": 293
		},

		"votosBlanco": {
			"grupoA": 51,
			"grupoB": 22,
			"grupoC": 241,
			"grupoD": 1
		},

		"candidatos": [
			{
				"candidato": {
					"id": id,
					"nombre": nombre,
					"apellidos": apellidos
				},
				"totalPonderado": 0.51,
				"votos": {
					"grupoA": 1220,
					"grupoB": 521,
					"grupoC": 54302,
					"grupoD": 89
				}
			},

			{
				"candidato": {
					"id": id,
					"nombre": nombre,
					"apellidos": apellidos
				},
				"totalPonderado": 0.29,
				"votos": {
					"grupoA": 1220,
					"grupoB": 521,
					"grupoC": 54302,
					"grupoD": 89
				}
			},


			{
				"candidato": {
					"id": id,
					"nombre": nombre,
					"apellidos": apellidos
				},
				"totalPonderado": 0.20,
				"votos": {
					"grupoA": 1220,
					"grupoB": 521,
					"grupoC": 54302,
					"grupoD": 89
				}
			}

		]
	}
}

// ( candidato:Candidato, totalPonderado:double, votos:HashMap? )
```