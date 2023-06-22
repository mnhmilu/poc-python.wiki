Certainly! Here's a complete example of FastAPI framework including environment setup and a simple CRUD (Create, Read, Update, Delete) operation:

1. **Environment Setup**:
   - Install FastAPI and Uvicorn (ASGI server) using pip:
     ```
     $ pip install fastapi uvicorn
     ```

2. **main.py**:
   ```python
   from fastapi import FastAPI
   from pydantic import BaseModel
   from typing import List

   app = FastAPI()

   # In-memory database
   database = []

   class Item(BaseModel):
       id: int
       name: str
       description: str

   @app.get("/items", response_model=List[Item])
   def read_items():
       return database

   @app.get("/items/{item_id}", response_model=Item)
   def read_item(item_id: int):
       for item in database:
           if item["id"] == item_id:
               return item
       raise HTTPException(status_code=404, detail="Item not found")

   @app.post("/items", response_model=Item)
   def create_item(item: Item):
       database.append(item)
       return item

   @app.put("/items/{item_id}", response_model=Item)
   def update_item(item_id: int, item: Item):
       for index, db_item in enumerate(database):
           if db_item["id"] == item_id:
               database[index] = item
               return item
       raise HTTPException(status_code=404, detail="Item not found")

   @app.delete("/items/{item_id}")
   def delete_item(item_id: int):
       for index, item in enumerate(database):
           if item["id"] == item_id:
               del database[index]
               return {"message": "Item deleted"}
       raise HTTPException(status_code=404, detail="Item not found")
   ```

3. **Run the Application**:
   - Run the application using Uvicorn:
     ```
     $ uvicorn main:app --reload
     ```

4. **Testing the API**:
   - Open your web browser or API testing tool (e.g., Postman) and test the following endpoints:
     - GET /items: Retrieve all items.
     - GET /items/{item_id}: Retrieve a specific item by ID.
     - POST /items: Create a new item.
     - PUT /items/{item_id}: Update an existing item.
     - DELETE /items/{item_id}: Delete an item by ID.

This example demonstrates the basic setup of a FastAPI application with a simple in-memory database. It defines routes for CRUD operations on an `Item` model. You can test the API endpoints using appropriate HTTP methods and verify the responses.

Remember to add error handling and database integration as per your requirements. FastAPI provides many additional features such as query parameters, request validation, dependency injection, authentication, and more, which you can explore in the FastAPI documentation for more advanced use cases.