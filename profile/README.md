# Dinero Público

**¿De dónde viene y a dónde va el dinero público en España?**

Dinero Público reúne los datos oficiales del gasto público (Ministerio de Hacienda, IGAE, INE y la Plataforma de Contratación del Sector Público) y los presenta de forma clara, con el menor tratamiento posible, para que cualquiera pueda consultarlos y sacar sus propias conclusiones. Sin valoraciones ni etiquetas: el dato original, su fuente y una explicación en lenguaje llano de lo que cubre cada cifra.

🌐 **Web:** [dinero-publico.github.io](https://dinero-publico.github.io/)
📦 **Datos abiertos (JSON):** [dinero-publico.github.io/datos](https://dinero-publico.github.io/datos/)

## Qué se puede consultar

| Sección | Qué muestra |
|---|---|
| **Estado** | Ejecución mensual de las cuentas del Estado (contabilidad nacional, últimos diez años) |
| **Presupuesto** | Presupuestos Generales del Estado por política y programa, con la marca de los años prorrogados |
| **Quién gasta** | Gasto por función (COFOG) de cada administración |
| **Comunidades** | Presupuestos autonómicos, entregas a cuenta y comparación por habitante, con los presupuestos prorrogados señalados |
| **Subvenciones** | Grandes beneficiarios, para qué se dan (convocatoria, finalidad, órgano, procedimiento) y subvenciones a partidos políticos |
| **Contratos** | Contratos públicos adjudicados: por tipo, procedimiento, administración y comunidad; mayores adjudicatarios y órganos; contratos con una sola oferta, pymes y fondos europeos; cruce con subvenciones |
| **Buscar** | Buscador de beneficiarios, convocatorias, partidos, programas y gasto autonómico |
| **Fuentes** | De dónde sale cada dato, cómo se trata y descargas |

La web es accesible (WCAG 2.2 AA), funciona en móvil y cada gráfico tiene su tabla de datos.

## Repositorios

- [**datos**](https://github.com/dinero-publico/datos): descarga, transforma y comprueba los datos oficiales y los publica como JSON abiertos.
- [**dinero-publico.github.io**](https://github.com/dinero-publico/dinero-publico.github.io): la web, que solo lee esos ficheros. La obtención de datos y la presentación van por separado.

## En qué estamos trabajando

Estamos construyendo una **plataforma de datos** propia que sustituirá poco a poco a los ficheros estáticos y permitirá explotar los datos de muchas más maneras:

```
Fuentes oficiales ──► ingesta (Python) ──► originales guardados (S3)
                           │ Protobuf
                           ▼
                        Kafka
                           │
                           ▼
                procesador (Quarkus nativo) ──► MongoDB ◄── API (Go) ◄── web nueva (SvelteKit)
```

- ✅ Kafka, registro de esquemas y esquemas Protobuf de población y contratos
- ✅ Ingesta en Python que guarda los originales y envía cada registro, sin cálculos, a Kafka
- ✅ Procesador en Quarkus (compilado nativo con GraalVM) que guarda las capas «bruto» y «procesado» en MongoDB
- ✅ API de solo lectura en Go: búsqueda con facetas, fichas, resúmenes y descargas
- ✅ Web nueva sobre la API: contratos, adjudicatarios, órganos y población
- 🔜 Publicación de la API y la web nueva en internet
- 🔜 Llevar a la plataforma el resto de fuentes (presupuestos, comunidades, subvenciones…)

Todo corre en un clúster Kubernetes (k3s) y se despliega y se puede recrear entero con Ansible.

---

Los datos proceden de fuentes públicas oficiales; cada sección enlaza a su origen. Si ves un error o echas en falta algún dato, abre una *issue* en el repositorio correspondiente.
