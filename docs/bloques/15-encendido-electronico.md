# Bloque 15 · Encendido electrónico y diagnóstico de chispa

*Clases 30 y 31*

Estas dos clases retoman el CDI del [bloque 5](05-encendido.md) y le suman lo que faltaba: por qué existe el avance, cómo leen la posición del pistón los sensores, la bujía y su temperatura. La clase 31 repasa el CDI de corriente directa, arma el de corriente alterna y cierra con un método para diagnosticar la falta de chispa.

## Qué se vio

- **Para qué sirve el encendido (clase 30):** la mezcla comprimida no se prende sola. Hace falta una chispa de varios miles de voltios, y en un momento exacto. Una explosión a destiempo se llama detonación: es como pegarle un martillazo al pistón cuando todavía sube. Una causa posible es un combustible de mala calidad.
- **Sensores de posición (clase 30):** un sensor mide todo el tiempo dónde está el pistón.
  - El **inductivo** funciona por inducción magnética. Cuando se acerca el material ferroso da un pico positivo, y al alejarse cae. Se usa con una rueda fónica (el ABS también la usa).
  - El **Hall** trabaja con un transistor y da una señal cuadrada: 0 V y, cuando pasa el diente, un pico de 5 V.
  - La referencia de 5 V es lo que le llega al sensor. La mayoría de los sensores (MAP, TPS, Hall) tienen 3 pines. El TPS tiene una resistencia variable interna.
- **Osciloscopio del simulador (clase 30):** se vio la señal del sensor inductivo como onda senoidal. Con dos señales superpuestas se compara la captora con el salto de chispa.
- **Por qué hay avance (clase 30):**
  - La llama tarda un tiempo en quemar la mezcla y ese tiempo no se puede apurar.
  - A más RPM queda menos tiempo, así que la chispa tiene que saltar antes.
  - Si saltara justo en el punto muerto superior (PMS), la mezcla se quemaría cuando el pistón ya bajó.
  - Tampoco conviene que el golpe más fuerte llegue en el PMS: la biela está recta y el empuje se pierde. Conviene un poco después, cuando el cigüeñal ya está descentrado.
  - Un escáner muestra el avance en grados y cómo cambia al acelerar. La pistola estroboscópica, conectada al cable de bujía, marca el avance real.
- **Encendido electrónico frente al platino (clase 30):** el captador (pick up) manda un pulso cuando pasa la saliente del volante. No tiene desgaste ni regulación. Antes algunos tenían una corredera para acercarlo o alejarlo; hoy va fijo.
- **Señal de la captora en un CDI (clase 30):** el volante tiene una sola ventana. Al empezar a pasar da un pico positivo y al terminar de pasar, uno negativo.
- **CDI (clase 30):** el generador o la batería cargan el capacitor, el tiristor (SCR) lo descarga de golpe y la bobina de alta eleva el voltaje a miles de voltios. Es el más común en motos chicas (110, 150). Puede ser DC-CDI (lo carga la batería) o AC-CDI (lo carga una bobina de baja del estator).
- **Pico inductivo (clases 30 y 31):** la corriente carga la bobina de baja (primario). El tiristor corta el paso de golpe y la bobina colapsa. Eso genera un pico inductivo y un campo magnético. El secundario tiene muchísimas más vueltas y multiplica ese voltaje.
- **La bujía (clase 30):** terminal, aislador cerámico, hexágono para la llave, rosca y electrodo de masa. El electrodo central es el positivo y el ganchito es el negativo. La chispa salta de positivo a negativo.
- **Grado térmico (clase 30):**
  - Bujía **caliente**: tarda más en refrigerarse. Va en motos de poca compresión y pocas RPM, como un 110.
  - Bujía **fría**: se refrigera rápido. Va en motos de mucha compresión y llevadas al límite, como un enduro monocilíndrico.
  - Una fría en un 110 nunca llega a su temperatura de trabajo.
- **Qué dice el color de la bujía (clase 30):**
  - Café con leche: sana. Está en su rango y se autolimpia.
  - Negra: la moto va pasada de nafta (rica). El combustible refrigera, la bujía no llega a los 450 °C y se carboniza. El carbón conduce y puede desviar la chispa.
  - Gris muy limpia, como nueva: poco combustible y exceso de temperatura. Puede derretir el electrodo, y la gota "pincha" el pistón.
- **Repaso del DC-CDI (clase 31):**
  - Camino del positivo: batería, fusible, llave de contacto. De ahí sale hacia el resto de la moto y hacia el CDI.
  - Para trabajar, el CDI necesita positivo y negativo, y además la señal de la bobina captora.
  - La elevación del volante le avisa al CDI que el pistón está en el PMS, en compresión. Esa es la sincronía entre lo eléctrico y lo mecánico: la puesta a punto, con la marca T del volante.
  - Después sigue el camino de la clase 30: capacitor, tiristor, bobina de alta, cable, capuchón (lleva elementos resistivos que cortan el ruido) y bujía. El negativo de la bujía vuelve por el motor y el chasis.
  - La chispa salta un poco antes del PMS, con la mezcla ya gasificada. Con mezcla rica no se quema todo el combustible.
- **AC-CDI (clase 31):**
  - La llave tiene 4 cables. Por dentro, una pieza que gira conecta el cable del CDI al negativo (llave afuera) o al positivo (llave en contacto).
  - El CDI se alimenta de una bobina de baja del estator: más ancha, con muchas más vueltas y envuelta en papel grueso. Un diodo rectifica la corriente y carga el capacitor; la descarga la comanda el tiristor.
  - **Apagado:** al sacar la llave, el cable del CDI queda a masa. El capacitor se descarga a masa, la bobina de alta no recibe nada y no hay chispa.
  - **Prueba:** si desenchufás la ficha de la llave y pateás la moto, arranca. Eso muestra que el CDI se alimenta por corriente alterna (el ejemplo fue una de 150).
  - Si la bobina del estator que carga el CDI es igual a las de carga, el sistema es de corriente alterna. Si es distinta (más grande y envuelta), se mencionó que la moto se alimenta de corriente directa.
- **Escopetazo (clase 31):** patear una moto sin chispa mete mezcla de más. Se comprime tanto que explota sola, como una detonación, y pega fuerte en la pierna.
- **Cables y fichas (clase 31):** en motos chinas casi todos los cables son del mismo color. Se citó, como ejemplo, la captora azul o azul con línea blanca, la salida a la bobina de alta negra con línea naranja o amarilla y el negativo verde. Los colores cambian con la marca. El fabricante argentino Pietcar tiene diagramas en su página. En el diagrama la ficha se ve de frente y una muesca marca la orientación.
- **Regulador de voltaje (clase 31, a pedido de una consulta):** limita el voltaje derivando el exceso a masa con un SCR, por eso se calienta. Puede quemarse abierto o cerrado. Abierto, la batería baja sin carga y la moto ya no arranca si se apaga. El sistema de carga se verá después del uso detallado del tester.
- **Triple bujía de la NS200 (clase 31):** una bujía central y dos esclavas, con bobinas separadas. Las esclavas saltan milisegundos después. Busca quemar toda la mezcla, acelerar un poco la llama y empujar el pistón más parejo, con menos emisiones. Si falla una esclava, la moto arranca igual, pero rinde distinto.
- **CDI programable (clase 31):** el profe dijo que no lo desarrolló y no dio datos. Solo comentó que permite programar el ángulo de salto de la chispa.
- **Lo que viene (clase 31):** la próxima clase es repaso de encendido y después, la última evaluación del año.

## Datos que hay que saber

| Dato | Valor de clase |
| --- | --- |
| Referencia de los sensores Hall, MAP y TPS | 5 V (la mayoría tiene 3 pines) |
| Carga del capacitor del CDI | 100 a 400 V |
| Luz de la bujía (electrodo central a masa) | 0,6 a 0,9 mm |
| Referencia de taller para esa luz | La hoja de una sierra, casi 1 mm |
| Rango térmico de la bujía (autolimpieza) | 450 a 950 °C |
| Batería sana en reposo | 12,6 a 12,7 V como mínimo; 12,64 V es el 100 % |
| Batería que ya no sostiene la carga | Alrededor de 12,15 a 12,10 V |
| Escala del tester para medir el negativo del CDI | 20 V de corriente continua |
| Lectura esperada en el negativo del CDI | Lo mismo que marca la batería |
| Voltaje máximo del regulador según los libros | 14,14 V (se vieron 14,60 y 14,70 V) |
| Batería de la consulta que no subía al acelerar | 12,4 V |
| Cables de la llave de contacto del AC-CDI | 4 |
| Bujías de la NS200 | 3 (1 central y 2 esclavas) |

- **Método para diagnosticar la falta de chispa (clase 31):**
  1. Primero ver si hay chispa. Se puede sacar el capuchón, apoyarlo a masa y patear. Es mejor usar un chispómetro.
  2. El chispómetro casero se arma con un trozo de cable de bujía, un trozo de manguera transparente tipo cristal y un capuchón. Va entre el cable de alta y la bujía. Deja ver la chispa en tiempo real, incluso acelerando.
  3. La chispa al aire es más fácil que dentro del cilindro, donde la compresión la dificulta. Una bujía en mal estado o con el electrodo muy abierto puede fallar solo bajo compresión.
  4. Si la moto tose o corcovea a ciertas RPM, mirá si la chispa se corta. Muchas veces la falla parece de carburador y es del encendido. No desarmes el carburador sin mirar la chispa.
  5. Si la chispa se corta, andá hacia atrás por el circuito: salida del CDI, bobina de alta, captora, alimentación.
  6. **Salida del CDI:** el tester no lee esos picos tan rápidos. El picómetro (se fabrica con soldador, estaño, plaqueta, capacitores y diodos) los aplana para que el tester los lea. Sin picómetro, con el tester solo se mide la continuidad del cable.
  7. **Bobina de alta:** se mide la resistencia contra el dato del fabricante, y se puede medir el primario y el secundario.
  8. **Bobina captora:** se mide su resistencia contra el dato del fabricante y su señal al pasar el volante. Una resistencia correcta no alcanza: si hay material ferroso pegado, la inducción cambia y la señal sale mal.
  9. **Negativo del CDI:** primero medí la batería. Después, con el tester en 20 V de continua, poné la pinza roja al positivo de la batería y la negra al cable negativo del CDI. Tiene que marcar lo mismo que la batería. Medí voltaje y no continuidad: en inyección electrónica la continuidad no se mide.
  10. **Cable de negativo:** puede estar limado o mordido y tocar masa por vibración o por mover el manillar. Eso corta el encendido. Revisá todo su recorrido.
  11. **Llave de contacto:** se puede desarmar sobre un paño blanco, limpiar los contactos y volver a armar. Puede convenir más que comprar una nueva.
- **Medí siempre la batería primero (clases 30 y 31):** una batería baja alimenta mal el capacitor del CDI. En inyección, con el tiempo, puede dar fallas en los sensores. El profe también mostró un tester de batería con aplicación, que se consigue en Mercado Libre.

## Preguntas para chequearte

1. ¿Por qué la chispa tiene que saltar antes del punto muerto superior y no justo en él? ¿Qué pasa con el avance cuando suben las RPM?
2. ¿Qué diferencia hay entre un sensor inductivo y uno Hall? ¿Cómo se ve la señal de cada uno?
3. ★ ¿Cuál es el rango térmico de la bujía? ¿Qué pasa si trabaja por debajo y qué pasa si se pasa por arriba?
4. ¿Qué color tiene una bujía sana y cuál es la luz entre electrodos? ¿Qué te dice una bujía negra y una gris muy limpia?
5. ¿Cómo apaga el motor el AC-CDI cuando sacás la llave? ¿Qué prueba hacés para saber si un CDI es de corriente alterna?
6. No hay chispa o se corta a ciertas RPM: ¿con qué herramienta la mirás y en qué orden revisás los elementos hacia atrás?
7. ¿Cómo medís el negativo del CDI con el tester? ¿En qué escala, con qué pinzas y qué tiene que marcar?
