## Example to learn Circuit Breaker

1. Install dependencies
````
pip install -r requirements.txt
````

2. Run api
````
 uvicorn main:app --port 8000
````

If you run the api and call the `GET` endpoint 5 times, you will eventually hit the open state of the circuit breaker. Since we are calling the wrong url `"https://swap1.dev"` instead of `"https://swapi.dev"`, the circuit breaker will never go back to close state, but irl it would happen.