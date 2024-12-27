### Create a virtual environment:

`python -m venv venv`

Windows: `venv\\Scripts\\activate`

### Search the path:

You need to search the path when is the virtual environment created and you need to activate.

### Active the environment:

Windows: `venv\\Scripts\\activate`
Linux/Mac: `source venv/bin/activate`

![image](https://github.com/user-attachments/assets/ceaeba54-c415-45b1-931b-51faee3736f4)


Note: if you have an error similar like this:

_.\Scripts\activate : No se puede cargar el archivo C:\Users\r3iza\Desktop\Python\app1\venv\Scripts\Activate.ps1 porque la ejecución de scripts
está deshabilitada en este sistema. Para obtener más información, consulta el tema about_Execution_Policies en 
https:/go.microsoft.com/fwlink/?LinkID=13_

You will need to change the policies, you can use the next command in the POWERSHELL AS ADMINISTRATOR: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine`