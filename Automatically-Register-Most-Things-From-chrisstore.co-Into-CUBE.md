```bash
#!/bin/bash -e

CHRIS_USER="${CHRIS_USER:-chris:chris1234}"

plugin_names=$(
  curl -s -H 'accept:application/json' \
  'https://chrisstore.co/api/v1/plugins/?limit=100' | jq -r '.results[] | .name'
)

computeresources=$(
  curl -s -u "$CHRIS_USER" -H 'accept:application/json' \
    https://cube.chrisproject.org/api/v1/computeresources/ | jq -r '.results[] | .name'
)

set +e

for plugin_name in $plugin_names; do
  for computeresource in $computeresources; do
    set -x
    docker-compose exec -T chris python plugins/services/manager.py register \
      --pluginname $plugin_name $computeresource
    { set +x; } 2> /dev/null
  done
done
```