# Pros:
 - Son herramientas utiles que nos permiten realizar la identificación de Bugs entre diferentes versiones de front.
 - No requieren una integración con la aplicación en cuestión dado que el único insumo necesario para llevarlas a cabo es la interfaz gráfica de una aplicación
 - Facilita que la ejecución de dichas pruebas se realice de forma paralela con el desarrollo.
 - Se puede llevar un rastro de los avances en su parte visual.

# Contras:
 - Este tipo de pruebas se puede implementar solo en aplicaciones que constantemente cambian en el back y no en el front.
 - En metodologías de trabajo ágil e incremental, los resultados obtenidos no serán los más acertados ya que en este tipo de desarrollos, generalmente las pantallas pueden variar abruptamente de un Sprint a otro.
 - Si los objetos o elementos cambian de posición dentro de la pantalla, puede generar bugs que no son reales.
 - Requiere que algunas etapas tengan intervención de un humano para definir si los hallazgos de estas pruebas corresponden a problemas de interfaz.
 - No es recomendable utilizar este tipo de pruebas si las aplicaciones objeto de dicho tipo de testing cambian radicalmente de versión.
 - Kraken cuando se encuentra con una prueba fallida, se detiene, y tenemos que resolver ese caso fallido para luego seguir con el resto de pruebas. Es mejor que el programa siga corriendo las pruebas para identificar cuales son el total de pruebas que no pasaron para hacer debugging, delegando entre varias personas del equipo.

