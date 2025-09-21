# Federated Learning for Secure and Private Network Monitoring Systems

This project demonstrates a simple federated learning setup for network monitoring using logistic regression. Each client trains a model on its own network data and sends encrypted model weights to a central server, which aggregates them to update the global model.

## Project Structure

```
federated-network-monitoring/
├── data/
│   ├── node1.csv
│   ├── node2.csv
├── models/
│   ├── logistic_regression.py
├── server/
│   ├── server.py
├── clients/
│   ├── client1.py
│   ├── client2.py
├── utils/
│   ├── encryption.py
│   ├── privacy.py
├── README.md
```

## How to Run

1. Install requirements:
   ```
pip install numpy pandas scikit-learn
   ```
2. Start the server:
   ```
cd server
python server.py
   ```
3. In separate terminals, run each client:
   ```
cd clients
python client1.py
python client2.py
   ```

## Security & Privacy
- Model weights are (dummy) encrypted before sending.
- Server aggregates weights using privacy-preserving averaging.

## Extend
- Replace dummy encryption with real cryptography.
- Add more clients and data.
- Use more advanced models or privacy techniques.
"# federated" 
