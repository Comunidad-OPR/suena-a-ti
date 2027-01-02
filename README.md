<picture><source media="(max-width: 600px)" srcset="arte/suena-a-ti-portada-cel.webp"><img src="arte/suena-a-ti-portada.webp" width="100%" alt="Suena a ti, skill gratis de OPR Solutions: tus textos, escritos como hablas tú. Un aviso formal de pedido listo queda como un mensaje cercano."></picture>

<p align="center">
  <a href="#instálala-en-claude"><img src="arte/boton-descargar.webp" height="52" alt="Instalar en Claude"></a>
  <a href="#úsala-en-chatgpt"><img src="arte/boton-copiar.webp" height="52" alt="Usar en ChatGPT"></a>
</p>

<p align="center">Gratis. No necesitas cuenta de GitHub ni saber programar.</p>
<p align="center"><sub>Proyecto independiente de OPR Solutions. No está afiliado a Anthropic ni a OpenAI, ni respaldado por ellos.</sub></p>

**Aprende cómo escribes con tres mensajes tuyos y arregla cualquier texto para que suene a ti, en español de México.**

Pedirle a la IA que escriba natural ayuda poco, porque natural no es un estilo: cada quien escribe distinto. Lo que sí funciona es enseñarle mensajes que tú ya mandaste.

<picture><source media="(max-width: 600px)" srcset="arte/suena-a-ti-que-hace-cel.webp"><img src="arte/suena-a-ti-que-hace.webp" width="100%" alt="Le das tres mensajes que ya mandaste y te regresa tu hoja de voz: cómo saludas, cómo son tus frases, cómo te despides y qué nunca dices."></picture>

## Instálala en Claude

<picture><source media="(max-width: 600px)" srcset="arte/suena-a-ti-instala-cel.webp"><img src="arte/suena-a-ti-instala.webp" width="100%" alt="Tres pasos: descarga el ZIP, prende Code execution and file creation y súbela en Plugins, Add, Upload plugin."></picture>

1. [Descarga el ZIP](https://github.com/Comunidad-OPR/suena-a-ti/releases/latest/download/suena-a-ti.zip) y no lo descomprimas.
2. Entra a [claude.ai](https://claude.ai) desde tu computadora. En **Settings > Capabilities**, prende **Code execution and file creation** (en algunas cuentas se llama **Create and edit files**).
3. Abre **Plugins > Add > Upload plugin** y sube el ZIP. Si tu menú dice **Customize**, entra a **Skills**, toca **+**, **Create skill** y **Upload a skill**.

Luego abre un chat, pega tu texto y tres mensajes tuyos, y escribe:

```
Usa la skill suena-a-ti. Arregla este correo para que suene como estos mensajes, que sí son míos.
```

Escoge uno donde das una buena noticia, uno donde pides algo y uno donde resuelves un problema. Quítales nombres y teléfonos.

## Úsala en ChatGPT

Ahí no se instala. [Descarga el ZIP](https://github.com/Comunidad-OPR/suena-a-ti/releases/latest/download/suena-a-ti.zip), súbelo a un chat nuevo y escribe:

```
Abre este ZIP, lee SKILL.md y sigue sus instrucciones. Arregla este correo para que suene como estos mensajes, que sí son míos.
```

La probamos así en el plan Go el 26 de diciembre de 2026 y funcionó.

## Qué te entrega

**Antes:** Me dirijo a ti con el propósito de informarte que hemos finalizado exitosamente la instalación de tu cocina. No solo cuidamos cada detalle, sino que garantizamos una experiencia integral. Adjunto encontrarás la factura por $48,300, con fecha límite de pago el 28 de febrero.

**Después:** Pao buenas! Ya quedó instalada tu cocina. Te mando la factura, son $48,300 y la fecha límite de pago es el 28 de febrero. Cualquier cosa me echas un grito

El texto listo para copiar, qué cambió de fondo y, si quieres, tu hoja de voz `mi-voz.md` para guardarla en un proyecto y no volver a explicarlo.

## Cómo aprende

<picture><source media="(max-width: 600px)" srcset="arte/suena-a-ti-decide-cel.webp"><img src="arte/suena-a-ti-decide.webp" width="100%" alt="Quita las frases infladas, deja iguales tus cifras y fechas, y te avisa si el texto no dice nada."></picture>

Se fija en cómo saludas, qué tan largas son tus frases, qué palabras repites y qué nunca dices, y de cada cosa busca una frase tuya que lo pruebe. Luego quita lo que delata a la IA en español: el relleno, las palabras infladas, los "no solo X, sino Y", las listas de tres y lo traducido del inglés. Conserva todos tus datos y no agrega ninguno.

Existen otras buenas para quitar huellas de IA, como [humanizalo](https://github.com/soyenriquerocha/humanizalo), de Enrique Rocha. La nuestra parte de tus propios mensajes.

## Más formas de pedírsela

<details>
<summary><b>No tienes ejemplos a la mano</b></summary>

```
Usa suena-a-ti y quítale a este texto lo que suena a IA.
```
</details>

<details>
<summary><b>Guardar tu forma de escribir</b></summary>

```
Usa suena-a-ti. Con estos mensajes hazme mi hoja de voz para guardarla.
```
</details>

<details>
<summary><b>Una publicación</b></summary>

```
Usa suena-a-ti con mi hoja de voz y arregla este texto para Instagram.
```
</details>

## Qué no hace

- **No promete engañar a un detector de IA.** Esos programas fallan, y la meta es que suene a ti.
- **No imita a otra persona sin su permiso.**
- **No inventa anécdotas ni opiniones.** Si el texto no dice nada, te lo va a decir.

No la hemos probado en una cuenta gratis de Claude. Usa lo que Claude dice que viene en ese plan.

## Sigue con estas

- [Contesta clientes](https://github.com/Comunidad-OPR/contesta-clientes), que contesta mensajes con tu hoja de voz.
- [Conoce tu negocio](https://github.com/Comunidad-OPR/conoce-tu-negocio), para que la IA también sepa qué vendes.
- [El plugin Clientes](https://github.com/Comunidad-OPR/clientes), con 5 skills y 2 agentes en una sola descarga.

¿Quieres que GitHub te avise cuando la mejoremos? Con tu cuenta, arriba a la derecha toca **Watch > Custom > Releases**. Y si te sirvió, déjale una **estrella**.

---

<p align="center">Hecho por <a href="https://oprsolutions.mx">OPR Solutions</a> para su comunidad · <a href="https://instagram.com/soyoswaldoopr">@soyoswaldoopr</a><br>Tecnología clara para crecer.</p>
