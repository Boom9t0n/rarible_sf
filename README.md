Требования:Python 3.x
API-ключ Rarible (бесплатный для базового использования)
Базовый URL API: https://api.rarible.org/v0.1

Код скрипта (rarible_nft_search.py):python

import requests
import json

# Ваш API-ключ от Rarible (замените на реальный)
API_KEY = 'YOUR_RARIBLE_API_KEY_HERE'

# Базовый URL API
BASE_URL = 'https://api.rarible.org/v0.1'

# Заголовки для запроса
headers = {
    'Authorization': f'Bearer {API_KEY}',  # Если ключ требуется в Bearer; проверьте docs
    'Content-Type': 'application/json'
}

def search_collections(limit=10):
    """
    Поиск популярных NFT-коллекций.
    Endpoint: GET /collections/byOwner?owner=0x0000000000000000000000000000000000000000 (или другой)
    Здесь используем endpoint для коллекций по популярности.
    """
    endpoint = f'{BASE_URL}/collections/popular'  # Пример; проверьте актуальный в docs.rarible.org
    params = {
        'limit': limit,
        'chainId': 1  # Ethereum mainnet; можно изменить на другие цепи (e.g., 137 для Polygon)
    }
    
    try:
        response = requests.get(endpoint, headers=headers, params=params)
        response.raise_for_status()  # Проверка на ошибки HTTP
        
        data = response.json()
        return data
    except requests.exceptions.RequestException as e:
        print(f"Ошибка запроса: {e}")
        return None

def print_collections(collections):
    """Вывод коллекций в читаемом формате."""
    if not collections:
        print("Нет данных для вывода.")
        return
    
    print("Популярные NFT-коллекции на Rarible:\n")
    for item in collections:
        print(f"Название: {item.get('name', 'N/A')}")
        print(f"Адрес: {item.get('id', 'N/A')}")
        print(f"Минимальная цена: {item.get('minPrice', 'N/A')} ETH")
        print(f"Общее количество: {item.get('totalSupply', 'N/A')}")
        print(f"Ссылка: https://rarible.com/collection/{item.get('id', '')}")
        print("-" * 40)

if __name__ == "__main__":
    # Поиск 5 популярных коллекций
    collections = search_collections(limit=5)
    
    if collections:
        print_collections(collections)
    else:
        print("Не удалось получить данные. Проверьте API-ключ и endpoint.")

Как запустить:Замените YOUR_RARIBLE_API_KEY_HERE на ваш реальный ключ.
Сохраните код в файл rarible_nft_search.py.
Запустите: python rarible_nft_search.py.

Пример вывода:

Популярные NFT-коллекции на Rarible:

Название: Bored Ape Yacht Club
Адрес: 0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d
Минимальная цена: 50.0 ETH
Общее количество: 10000
Ссылка: https://rarible.com/collection/0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d
----------------------------------------
...

Примечания:Endpoint: Я использовал примерный /collections/popular на основе документации. Для точных endpoint'ов проверьте официальную API Reference (base URL: https://api.rarible.org/v0.1). Другие полезные: /nfts/byCollection/{collectionId} для NFT в коллекции или /orders/sell/byItemId для минтинга/продажи.
Аутентификация: Некоторые endpoint'ы требуют Bearer-токен. Если ключ не нужен, удалите заголовок Authorization.
Расширение: Чтобы минтить NFT, используйте SDK Rarible (npm install @rarible
/sdk для JS) или добавьте Web3-интеграцию (e.g., с ethers.py для Python).
Если это не то, что вы имели в виду (например, скрипт для другого "rarible"), уточните!

Если нужно доработать (добавить минтинг, поиск по ключевым словам или интеграцию с blockchain), дайте больше деталей.

