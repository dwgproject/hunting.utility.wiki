Struktura odpowiedź
Wynik połączenia - ConnectorResult
* Odpowiedź serwera - Response
  * Ładunek - Payload

public class ConnectorResult<TResult>  where TResult : new()
{
    public bool IsSuccess { get; private set; }
    public string Message { get; private set; }
    public TResult Result { get; private set;}

    public ConnectorResult(TResult result)
    {
         IsSuccess = true;
         Result = result;
    }

    public ConnectorResult(string message)
    {
        Init();
        Message = message;
    }
    public ConnectorResult()
    {
       Init();
    }

    private void Init(){
        IsSuccess = false;
        Result = new TResult();
    }        
}
	
    public class Response<TData>
    {
        public bool IsSuccess { get; set; }
        public string PayloadType { get; set; }
        public TData Payload { get; set; }
        public string Code { get; set; }
    }
	
używane są 2 konstruktory 
string - failure
object - success

komenda
resultat - nie sprawdzamy nie powinno być nulla
przykład obsługi wyniku w komendzie

Response<IEnumerable<Role>> connectorResult = WinApiConnector
if (connectorResult.IsSuccess)//powiodło połączenie przez connectora
{
	if (connectorResult.Result.IsSuccess)//powiodło się działanie na serwerze
	{
		connectorResult.Result.Payload
	}
	else
	{
		//informacja o niepowidzeniu akcji po stronie serwera
		//Można wykorzystać "code"
	}
}

zwracamy bład

Trash
string ss = rows[1].GetType().GetProperty("Column2").GetValue(rows[1]) as string;
