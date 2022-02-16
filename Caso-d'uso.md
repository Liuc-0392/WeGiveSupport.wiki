1.  ### Accesso a risorsa sprovvisti di token JWT o con token JWT scaduto
Richiesta GET https://wegivesupport.net/api/tickets  
Risultato atteso: errore con header di risposta **401 - Unauthorized**  
Risultato ricevuto:  
![image](https://user-images.githubusercontent.com/56095648/154170817-54164d29-4ca1-4de9-84a4-619b981aa55a.png)

2.  ### Login agente con credenziali corrette
Richiesta POST https://wegivesupport.net/api/auth  
Risultato atteso: **200 - OK**  
Risultato ricevuto:  
![image](https://user-images.githubusercontent.com/56095648/154171313-2ed407b0-6a74-4b96-a55b-cf7f6efefd15.png)  

3. ### Nuovo tentativo di accesso a risorsa  
Richiesta GET https://wegivesupport.net/api/tickets  
Risultato atteso: **200 - OK** con restituzione lista completa di ticket in formato JSON  
Risultato ricevuto:  
![image](https://user-images.githubusercontent.com/56095648/154172167-f83926d5-f194-4634-82ed-2425edabe701.png)

4. ### Visualizzazione delle informazioni di uno specifico ticket della lista restituita  
Click sul link diretto del ticket x
Richiesta GET https://wegivesupport.net/api/tickets/x  
Risultato atteso: **200 - OK** con restituzione dei dati del ticket in formato JSON  
Risultato ricevuto:  
![image](https://user-images.githubusercontent.com/56095648/154172995-82f78aac-d1e7-467a-a771-bc1a80a71649.png)



