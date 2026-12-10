# desafio-brute-force-medusa
simular ataques de força bruta em um laboratório controlado para entender como acontecem e como evitá-los.
montei o ambiente de teste usando os VMs KAli Linux para simular os ataque ao Metasploitable 2/DVWA no VirtualBox usando rede host-only pois isola a máquina virtual (VM) da internet e da rede física local, permitindo comunicação apenas entre as próprias VMs e com o computador hospedeiro(configurações utilizadas)

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/91866931-755f-408d-8dbd-033a2d2dabaf" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/455f403a-411b-418c-a768-d9ba520c86e6" />

## Simulação de FTP
Abrindo o nosso terminal no kali Linux faço uma varredura usando um comando "nmap -V" onde localizo um host com algumas portas abertas (sendo um ambiente  controlado sabemos que esse IP é da nossa outra maquina)  e vemos que algumas portas estão abertas sendo uma a FTP, ao se conectar com essa porta e a mesma pedir um usuário e senha criamos wordlits e usamos a ferramenta medusa para força o acesso encontrando login e senhas validas e assim conseguindo a  comunicação com o FTP 
--podendo evitar esse tipo de ataque evitando tipos de serviços desnecessários, usar protocolos mais modernos e senha mais longas e dificeis de adivinhar 
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/e0deb2a1-d6c9-47ab-be84-a2fa84195966" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/de29eb37-bf81-4d53-9951-178230c80be3" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/8fbd370c-b2a4-4e1b-b660-69fa766d6301" />

##












