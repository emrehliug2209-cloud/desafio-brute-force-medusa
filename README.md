# desafio-brute-force-medusa
simular ataques de força bruta em um laboratório controlado para entender como acontecem e como evitá-los.
montei o ambiente de teste usando os VMs KAli Linux para simular os ataque ao Metasploitable 2/DVWA no VirtualBox usando rede host-only pois isola a máquina virtual (VM) da internet e da rede física local, permitindo comunicação apenas entre as próprias VMs e com o computador hospedeiro(configurações utilizadas)

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/91866931-755f-408d-8dbd-033a2d2dabaf" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/455f403a-411b-418c-a768-d9ba520c86e6" />

## Simulação de FTP
Abrindo o nosso terminal no kali Linux faço uma varredura usando um comando "nmap -V" onde localizo um host com algumas portas abertas (sendo um ambiente  controlado sabemos que esse IP é da nossa outra maquina)  e vemos que algumas portas estão abertas sendo uma a FTP, ao se conectar com essa porta e a mesma pedir um usuário e senha criamos wordlits e usamos a ferramenta medusa para força o acesso encontrando login e senhas validas e assim conseguindo a  comunicação com o FTP 
--podendo evitar esse tipo de ataque evitando tipos de serviços desnecessários, usar protocolos mais modernos mantendo sempre atualizados, senha mais longas e difíceis de decifra, autentifica de dois fatores 
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/e0deb2a1-d6c9-47ab-be84-a2fa84195966" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/de29eb37-bf81-4d53-9951-178230c80be3" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/8fbd370c-b2a4-4e1b-b660-69fa766d6301" />

## Simulação de tentativas em formulário web
com a pagina na web Damn Vulnerable Web Application (DVWA) uma pagina voltada para testes de ataques vemos uma pagina que solicita um login e senha, criado novamente wordlist para realizarmos a automação de tentativas no formulário e conseguir uma combinação de sucesso tivemos acesso a pagina
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/b341c7b6-8bdd-4ee8-a0a4-fb7bda8aa8eb" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/3b07fdf9-f9dd-4156-afa4-ec5a54721aee" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/25258834-b62b-44fd-960e-f44e2b3d0481" />
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/928f6e4f-5bb9-4eb6-8010-fdaba839ec3c" />

##Simulando ataque password spraying em SMB

nesta simularemos um ataque a uma com serviço SMB (Server Message Block) mal programado e com a ideia de vazamento de lista de   
















