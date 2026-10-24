<div align="center">

# Active Directory automatisé avec Ansible

**Déploiement d'un contrôleur de domaine Windows Server (AD DS, DNS, DHCP, OU et utilisateurs) en quelques commandes**

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-003366?style=for-the-badge&logo=microsoft&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

</div>

---

## Objectif

Remplacer la configuration manuelle d'un contrôleur de domaine par de l'**infrastructure as code** : depuis un poste Linux, Ansible pilote un Windows Server via **WinRM** et le transforme en DC opérationnel pour le domaine `lab.local`.

## Ce qui est déployé

```mermaid
flowchart LR
    ctl[Nœud de contrôle<br/>Ansible] -->|WinRM 5985 · NTLM| dc
    subgraph dc[dc01 · Windows Server · 192.168.10.230]
        a[1. Rôle AD DS] --> b[2. Forêt lab.local<br/>+ DNS intégré]
        b --> c[3. Zone DNS inverse<br/>+ étendue DHCP]
        c --> d[4. OU et utilisateurs]
    end
```

| Playbook | Rôle |
|----------|------|
| [`install_ad.yml`](install_ad.yml) | Installe le rôle AD Domain Services et ses outils |
| [`promote_dc.yml`](promote_dc.yml) | Crée la forêt `lab.local`, promeut le serveur en DC avec DNS, redémarre si besoin |
| [`configure_dns_dhcp.yml`](configure_dns_dhcp.yml) | Zone inverse `10.168.192.in-addr.arpa`, rôle DHCP autorisé dans l'AD, étendue `192.168.10.100-200` |
| [`struct_uo_users.yml`](struct_uo_users.yml) | OU `Services` avec les sous-OU `Techniciens` et `Informaticiens`, création des comptes |
| [`site.yml`](site.yml) | Enchaîne les quatre playbooks dans le bon ordre |

## Prérequis

- Nœud de contrôle Linux ou WSL avec Ansible et `pywinrm` (`pip install pywinrm`)
- Windows Server 2019/2022 avec WinRM activé et une IP fixe
- Collections Ansible :

```bash
ansible-galaxy collection install -r requirements.yml
```

## Utilisation

```bash
# 1. Secrets : copier le modèle, le remplir puis le chiffrer
cp group_vars/windows/vault.yml.example group_vars/windows/vault.yml
ansible-vault encrypt group_vars/windows/vault.yml

# 2. Vérifier la connexion WinRM
ansible windows -i inventory.ini -m ansible.windows.win_ping --ask-vault-pass

# 3. Déployer
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

## Gestion des secrets

Aucun mot de passe n'est écrit en clair dans le dépôt. Le mot de passe WinRM, celui du mode restauration (DSRM) et le mot de passe initial des utilisateurs sont lus depuis `group_vars/windows/vault.yml`, chiffré avec **Ansible Vault** et exclu de Git.

## Points clés

- **Idempotence** : les modules `microsoft.ad.ou` et `microsoft.ad.user` ne créent que ce qui manque, et le script DHCP vérifie l'existence de l'étendue avant de la créer
- **Redémarrages gérés** : `win_reboot` n'est déclenché que si la promotion l'exige
- **Variables centralisées** : domaine, adressage et plages DHCP en tête de chaque playbook

## Pistes d'amélioration

- WinRM en HTTPS (5986) avec certificat valide, ou Kerberos à la place de NTLM
- Refactorisation en rôles Ansible (`ad_ds`, `dns`, `dhcp`, `ad_objects`)
- Utilisateurs et OU décrits dans un fichier de variables plutôt que dans le playbook
- Tests avec Molecule
