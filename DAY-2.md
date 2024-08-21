# Day2 - Docker with ML
## CLI Commands:

`docker inspect <image>`:
![image](https://github.com/user-attachments/assets/666737c5-d401-4465-8c20-b52f22c39ec8)

`docker save -o <tar name> <image> and docker load --input <tar name>`:
![image](https://github.com/user-attachments/assets/9a7a4d74-346c-4648-b9bd-2d5eb1fd918c)

![image](https://github.com/user-attachments/assets/37514d59-96a5-4964-befb-fb5110e47672)

`docker exec -it <container_id> /bin/bash`:
![image](https://github.com/user-attachments/assets/b018a6a6-e3f2-488a-9379-1c3f00d908e1)

 `docker rename <old container name> <new container name>`:
![image](https://github.com/user-attachments/assets/3db31bab-a12f-452a-9750-101424b08085)

`docker history <image>`:
![image](https://github.com/user-attachments/assets/c518efc4-4ec5-4c57-be3e-c217d8ea0825)

`docker system prune`:

![image](https://github.com/user-attachments/assets/be56c0b5-f2a3-4054-98b3-10cfe9069c28)
## Docker Compose:
### yml file:
![image](https://github.com/user-attachments/assets/8eea8c96-3279-4816-b8f0-4a7d08e62cea)


`docker compose version`:

![image](https://github.com/user-attachments/assets/2e556490-ab3f-4926-8b54-dacc1af497f9)

`docker compose up`:
![Screenshot 2024-08-13 153435](https://github.com/user-attachments/assets/9ed31a26-fa99-43a1-8d12-4c9b1a662c24)

`docker compose up -d`:
![Screenshot 2024-08-13 153447](https://github.com/user-attachments/assets/edfb064f-f25f-4fb9-ad1a-06b92272b1cd)

`docker compose ps`:
![Screenshot 2024-08-13 153500](https://github.com/user-attachments/assets/d253ecf0-9e28-415b-b61c-40d812dd2130)

`docker compose restart`:
![Screenshot 2024-08-13 153508](https://github.com/user-attachments/assets/5bd0f882-728e-48b1-a6cc-a349021b5c46)

`docker compose down`:
![Screenshot 2024-08-13 153518](https://github.com/user-attachments/assets/7c7df35c-eced-4551-ad3d-db621e5ce844)

`docker compose logs`:
![Screenshot 2024-08-13 153541](https://github.com/user-attachments/assets/51b33539-a193-4925-ba96-4f1c3a62c70e)

`docker compose stop`:
![Screenshot 2024-08-13 153529](https://github.com/user-attachments/assets/a37758c6-e5e5-4ed0-8413-339755e28e7c)

3. ## Docker ML file:
app.py:

![image](https://github.com/user-attachments/assets/11def9c0-a736-467e-a629-ed8231932c27)

Output:
![image](https://github.com/user-attachments/assets/b9dc2ab7-ee43-47cc-82af-6e4b5043f464)

Dockerfile:

![image](https://github.com/user-attachments/assets/72b7b385-847b-4f69-9a48-7d26d85909e6)

Pushing into docker:

![image](https://github.com/user-attachments/assets/d62ad72f-97b6-447e-873e-3eb180ded395)

Running the docker img:

![image](https://github.com/user-attachments/assets/dc07bd5a-c32c-488c-bb98-9c3994fc3145)








