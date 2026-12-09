The Docker container builds and runs itself from the ansible playbook.

Set the desired IP in your inventory.ini to replace mine.
Run:
ansible-galaxy install -r requirements.yml
from the host machine. This will install geerlingguy and the community collection.

Run:
ansible-playbook --private-key ~/.ssh/YOUR_KEY -i inventory.ini deploy.yml
from the host machine. This will execute the playbook at your destination machine.

Run:
curl -i -X POST http://localhost:3000/api/shorten \
    -H 'Content-Type: application/json' \
    -d '{"url":"https://example.com"}'
from the destination machine. This should return an HTTP 200 OK response.

I used Claude for some Ansible syntax when I got lost but the chud highkey barely helped.