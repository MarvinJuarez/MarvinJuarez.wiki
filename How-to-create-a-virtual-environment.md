### Create a virtual environment:

`python -m venv venv`

### Active the environment:

Windows: `venv\\Scripts\\activate`

Linux/Mac: `source venv/bin/activate`

Note: if you have an error similar like this:

_.\Scripts\activate : No se puede cargar el archivo C:\Users\r3iza\Desktop\Python\app1\venv\Scripts\Activate.ps1 porque la ejecución de scripts
está deshabilitada en este sistema. Para obtener más información, consulta el tema about_Execution_Policies en 
https:/go.microsoft.com/fwlink/?LinkID=13_

You will need to change the policies, you can use the next command in the POWERSHELL AS ADMINISTRATOR: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine`

