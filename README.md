# TP 6 — Simuler un conflit de réservation concurrent et démontrer l'Optimistic Locking avec `@Version`

## Objectif

Ce TP illustre le mécanisme d'**Optimistic Locking** en JPA via l'annotation `@Version`. Il simule un scénario réel où deux threads tentent de modifier simultanément la même réservation en base de données, et démontre comment JPA détecte et gère ce conflit.



## Concepts clés

### Qu'est-ce que l'Optimistic Locking ?

L'Optimistic Locking est une stratégie de contrôle de concurrence qui part du principe que les conflits sont **rares**. Au lieu de verrouiller la ligne en base de données, JPA :

1. Lit l'entité avec son numéro de version (`version = 0`)
2. Autorise la modification en mémoire
3. Au moment du `commit`, vérifie que la version en base n'a **pas changé**
4. Si la version a changé (un autre thread a déjà modifié), JPA lève une `OptimisticLockException`

### L'annotation `@Version`

```java
@Version
private Long version;


- JPA gère automatiquement ce champ — ne jamais le modifier manuellement
- Incrémenté à chaque `UPDATE` réussi
- Si deux transactions lisent `version = 1`, seule la première à committer réussira ; la seconde recevra une `OptimisticLockException
```
### Captures d'écran :
1. Première exécution
 
   <img width="748" height="408" alt="Screenshot 2026-03-05 123333" src="https://github.com/user-attachments/assets/ecf66d29-2920-47c7-9f91-d11396d9059f" />

   <img width="954" height="509" alt="Screenshot 2026-03-05 123349" src="https://github.com/user-attachments/assets/0a1321d4-b3af-4d8d-9b49-52ca6b74f8ec" />

   <img width="874" height="598" alt="Screenshot 2026-03-05 123407" src="https://github.com/user-attachments/assets/3b0a4295-c46e-4818-b223-ccd89227a94b" />

   <img width="906" height="535" alt="Screenshot 2026-03-05 123419" src="https://github.com/user-attachments/assets/b5a05748-d6b9-405b-b694-6c48e54bb935" />

   <img width="686" height="297" alt="Screenshot 2026-03-05 123437" src="https://github.com/user-attachments/assets/85b9a89a-383e-4557-b815-222d287f3ad6" />

   <img width="733" height="399" alt="Screenshot 2026-03-05 123447" src="https://github.com/user-attachments/assets/021cf98c-f184-4619-acd5-9b20253e7dd0" />

   <img width="849" height="611" alt="Screenshot 2026-03-05 123509" src="https://github.com/user-attachments/assets/d482ec5c-20b2-439a-8055-c0374abd4cf9" />

   <img width="934" height="539" alt="Screenshot 2026-03-05 123521" src="https://github.com/user-attachments/assets/ae60b775-1b04-443d-a7bf-74c2db81467f" />

   <img width="912" height="668" alt="Screenshot 2026-03-05 123536" src="https://github.com/user-attachments/assets/9bb87c22-5cba-4ab4-8901-7c43f8580277" />

   <img width="1691" height="377" alt="Screenshot 2026-03-05 123605" src="https://github.com/user-attachments/assets/bbe92dbd-d993-456d-9751-1e91a91065d7" />

   <img width="1687" height="475" alt="Screenshot 2026-03-05 123629" src="https://github.com/user-attachments/assets/08e2ab32-b719-4608-a845-e7b206adcd48" />

   <img width="861" height="435" alt="Screenshot 2026-03-05 123641" src="https://github.com/user-attachments/assets/861b02d0-7491-49ad-8d40-8f7162273401" />

   <img width="752" height="489" alt="Screenshot 2026-03-05 123651" src="https://github.com/user-attachments/assets/319f9260-1ac4-4360-bf50-e38067382ac1" />

   <img width="797" height="436" alt="Screenshot 2026-03-05 123701" src="https://github.com/user-attachments/assets/8c091a69-d54d-4e9c-91c6-9f1674f0e929" />

   <img width="670" height="461" alt="Screenshot 2026-03-05 123714" src="https://github.com/user-attachments/assets/6cc9d85c-6a5b-4586-b786-acd9bcf8f8d9" />

   <img width="826" height="456" alt="Screenshot 2026-03-05 123728" src="https://github.com/user-attachments/assets/dc94862c-3f22-4d03-a5ea-a1c03a69e47f" />

   <img width="1068" height="658" alt="Screenshot 2026-03-05 123848" src="https://github.com/user-attachments/assets/948cea6d-44fc-4ea1-92cd-f813495dcd84" />

   <img width="1588" height="566" alt="Screenshot 2026-03-05 123902" src="https://github.com/user-attachments/assets/fe3cf115-a619-4a58-9d03-8d1cd5cd2713" />

 2. Deuxième exécution

   <img width="1042" height="783" alt="Screenshot 2026-03-05 132843" src="https://github.com/user-attachments/assets/85310fa7-60ce-4a19-add5-fe3a7284517c" />

   <img width="811" height="594" alt="Screenshot 2026-03-05 132906" src="https://github.com/user-attachments/assets/2bf2cfcf-62e3-40e8-b2c1-eff3c856b5bc" />

   <img width="888" height="520" alt="Screenshot 2026-03-05 132919" src="https://github.com/user-attachments/assets/95ececf4-1707-486a-b4b5-07a2b26e09e0" />

   <img width="848" height="324" alt="Screenshot 2026-03-05 132943" src="https://github.com/user-attachments/assets/3610f140-17f3-4a97-9ba3-85b6f5e28af7" />

   <img width="823" height="660" alt="Screenshot 2026-03-05 133010" src="https://github.com/user-attachments/assets/66a6c242-2d5b-4ae6-98ce-ec2480333a87" />

   <img width="1034" height="629" alt="Screenshot 2026-03-05 133031" src="https://github.com/user-attachments/assets/a76c3f59-d530-4dc3-b7a6-0528bf301761" />

   <img width="1522" height="501" alt="Screenshot 2026-03-05 133050" src="https://github.com/user-attachments/assets/0af6be52-8a85-4b45-b07e-b6db9494b85c" />

   <img width="1005" height="666" alt="Screenshot 2026-03-05 133651" src="https://github.com/user-attachments/assets/1d585b6f-000c-46ad-8989-1d575df120ac" />

   <img width="1689" height="312" alt="Screenshot 2026-03-05 133736" src="https://github.com/user-attachments/assets/23bcfaad-7818-4744-8842-08d4334d8ea4" />

   <img width="1687" height="504" alt="Screenshot 2026-03-05 134950" src="https://github.com/user-attachments/assets/11bfab5a-7410-4a91-b203-f98ef8d4b2d5" />

   <img width="855" height="434" alt="Screenshot 2026-03-05 135013" src="https://github.com/user-attachments/assets/4aab25e1-d1cc-46f9-b8b2-030107155fda" />

   <img width="814" height="506" alt="Screenshot 2026-03-05 135036" src="https://github.com/user-attachments/assets/8b013254-f9f4-4a72-a712-282f25f41626" />

   <img width="1053" height="450" alt="Screenshot 2026-03-05 135053" src="https://github.com/user-attachments/assets/c58dfbc5-c24e-4b6b-84a0-15639f623ed6" />

   <img width="957" height="475" alt="Screenshot 2026-03-05 135138" src="https://github.com/user-attachments/assets/8dfedec4-a1cc-4deb-9660-918787a549d4" />

   <img width="1159" height="465" alt="Screenshot 2026-03-05 145824" src="https://github.com/user-attachments/assets/401793dd-4f3a-40a9-9642-21431f3144c2" />

   <img width="1067" height="654" alt="Screenshot 2026-03-05 145840" src="https://github.com/user-attachments/assets/5a53dbdb-add2-4e66-8f01-61b9c4b9c02a" />

   <img width="1019" height="642" alt="Screenshot 2026-03-05 145900" src="https://github.com/user-attachments/assets/df68bc17-81d8-462d-bf0d-bfefddd5d8b3" />

   <img width="829" height="608" alt="Screenshot 2026-03-05 145918" src="https://github.com/user-attachments/assets/6769204c-cda9-4439-8ce9-b9974179a527" />

   <img width="889" height="524" alt="Screenshot 2026-03-05 145937" src="https://github.com/user-attachments/assets/ca85a360-465b-4cd5-be91-4b06b1e13a24" />

   <img width="1550" height="316" alt="Screenshot 2026-03-05 150003" src="https://github.com/user-attachments/assets/1877ed51-28d5-47d3-a9fc-a4a15a120ec6" />

   <img width="894" height="457" alt="Screenshot 2026-03-05 150020" src="https://github.com/user-attachments/assets/777ac30a-0441-4909-92fe-8b65d59339c0" />

   <img width="1688" height="331" alt="Screenshot 2026-03-05 150052" src="https://github.com/user-attachments/assets/c72ee024-550d-4ea4-afd9-05aa48db5083" />

   <img width="963" height="463" alt="Screenshot 2026-03-05 150107" src="https://github.com/user-attachments/assets/db2ac705-3b6e-4335-9d6d-b48b70de5046" />

   <img width="954" height="564" alt="Screenshot 2026-03-05 150125" src="https://github.com/user-attachments/assets/89c420d5-b7f2-49ed-b5c3-e2d2979ba7a7" />

   <img width="1136" height="424" alt="Screenshot 2026-03-05 150141" src="https://github.com/user-attachments/assets/ec37ea0f-e352-4ff6-b5fa-29addbda5ecb" />

   <img width="918" height="465" alt="Screenshot 2026-03-05 150156" src="https://github.com/user-attachments/assets/6a07f7fa-10bb-47e1-a16a-3a060f1dcdd0" />

   <img width="955" height="469" alt="Screenshot 2026-03-05 150234" src="https://github.com/user-attachments/assets/5779a41a-60ce-45d9-b152-63a51ce3aa15" />

   <img width="986" height="512" alt="Screenshot 2026-03-05 150253" src="https://github.com/user-attachments/assets/a5bdb63a-a058-4768-80f1-35eefa9fc1b3" />

   <img width="806" height="435" alt="Screenshot 2026-03-05 150319" src="https://github.com/user-attachments/assets/617da0f2-b83b-4a51-b0a7-f71ac5458e18" />

   <img width="695" height="462" alt="Screenshot 2026-03-05 150330" src="https://github.com/user-attachments/assets/cf6f68fe-7478-4e4f-8466-1f546c8e018c" />

   <img width="854" height="649" alt="Screenshot 2026-03-05 150407" src="https://github.com/user-attachments/assets/7ea1929d-4c52-4c63-813a-993deff1e22e" />

   <img width="1134" height="591" alt="Screenshot 2026-03-05 150417" src="https://github.com/user-attachments/assets/4ded461f-2ee8-48ac-85cb-f6e81dc04ce0" />





   





   



   













   






   


















