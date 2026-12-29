# Visualizador Urológico 3D

Aplicação e scripts de apoio para visualização interativa de modelos anatômicos urológicos em 3D.

## Privacidade e LGPD

- **Apenas código e templates:** este repositório contém exclusivamente código-fonte, scripts auxiliares e templates. **Nunca** armazene ou versione exames médicos (DICOM, NIfTI, NRRD), cenas clínicas (`.mrb`, `.mrml`) ou malhas 3D derivadas de pacientes reais.
- A pasta `demo/` é reservada exclusivamente para malhas **fictícias ou sintéticas** destinadas a demonstração e testes (`.glb` / `.stl`).
- As regras de bloqueio estão configuradas no arquivo `.gitignore` para prevenir o versionamento acidental de dados sensíveis.

## Execução Local (Client-Side)

- O visualizador (`visualizador_urologico_3d.html`) roda **localmente no navegador (client-side)**, sem envio automático de arquivos para servidores externos.
- Os modelos locais carregados durante o uso permanecem restritos à máquina do usuário.

## Aviso de Uso Clínico

- **Uso restrito:** esta ferramenta destina-se exclusivamente a **apoio visual, educação do paciente e planejamento conceitual**.
- **Não substitui** a revisão corte a corte nos planos originais (axial, coronal e sagital) nem estações de trabalho médicas certificadas para diagnóstico ou decisão clínica definitiva.

## Estrutura do Projeto

```text
.
├── .gitignore
├── README.md
├── visualizador_urologico_3d.html
├── scripts/
│   ├── exportar_uro_3d.py
│   └── consolidar_glb.py
└── demo/
    └── .gitkeep
```
