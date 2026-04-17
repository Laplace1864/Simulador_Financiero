# Simulador_Financiero

**Financial_Simulator - Simulador de Inversiones**

**Descripción:** Una aplicación que simula un portafolio financiero de inversiones, trayendo información desde el paquete yfinance. Con objetivo de seguir la rentabilidad de inversiones y transacciones realizadas por un usuario. Financial_Simulator gestiona los activos y calcula la rentabilidad de los mismos.

**Características principales:**

- Soporte para Renta Variable (Acciones) y Renta Fija (CDTs).

- Cálculo de comisiones de bróker.

- Visualización gráfica del historial.

**Instalación:** 
1. Crear un entorno virtual en una carpeta destino desde el CMD o la terminar de VisualStudio con el comando ``python -m venv env``
2. activar el entorno con el comando ``.env\Scripts\activate``. Un texto verde "(env)" aparecerá el principio de la dirección si todo se hizo correctamente.
3. En caso de tener errores al activarlo, abrir Windows Powershell como administrador y ejecutar el comando ``Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser``, el cual permite la ejecucion de scrips sin certificado locales. Una vez hecho eso, repetir el paso 2
4. Con el entorno virtual "env" activado, ejecutar el comando para instalar todas las dependencias del proyecto: ``pip install -r requirements.txt``
5. Para corroborar la informacion de la version instalada ejecutar en la terminal de visual studio el comando "pip freeze"
6. Con todo lo anterior configurado, puedes ejecutar la aplicación en un servidor local con el comando ``python manage.py runserver``


**Tecnologías:** Python, Django, SQLite, yfinance, Pandas/Matplotlib. 