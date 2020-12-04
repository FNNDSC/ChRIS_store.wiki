```bash
#!/bin/bash
# purpose: automatically upload plugins from Github.com
#          under FNNDSC with the tag "chris-app" to chrisstore.co
# dependencies: jq httpie
# usage: STORE_USER=chris:chris1234 ./autostore.sh  # (not the real password ofc)
# TODO: max 100 plugins, gotta use pagination after that

org='FNNDSC'
search="topic:chris-app org:$org"

chrisstore='chrisstore.co'

ghapi='api.github.com/search/repositories'
contenttype='application/vnd.github.v3+json'

repos=$(https GET $ghapi "accept:$contenttype" q=="$search" per_page==100 | jq -r '.items[] | .full_name')

descriptor_file=$(mktemp --suffix .json)

for ghrepo in $repos; do
  printf "$(tput sgr0)%-40s$(tput dim)" "$ghrepo"

  # FNNDSC/pl-simpledsapp -> pl-simpledsapp
  plname=$(echo $ghrepo | sed "s/$org\///")
  # FNNDSC/pl-simpledsapp -> fnndsc/pl-simpledsapp
  dock_image=${ghrepo,,}

  docker pull -q $dock_image > /dev/null
  printf .
  script=$(docker inspect --format '{{ (index .Config.Cmd 0)}}' $dock_image)
  printf .
  docker run --rm $dock_image $script --json > $descriptor_file 2> /dev/null
  printf .

  # optionally, remove the images
  docker rmi $dock_image > /dev/null 2>&1 &

  res=$(
    https --check-status -p b -a "$STORE_USER" -f POST      \
      "$chrisstore/api/v1/plugins/" dock_image=$dock_image  \
      "descriptor_file@$descriptor_file" name=$plname       \
      public_repo="https://github.com/$ghrepo" 2> /dev/null
  )
  success=$?
  tput sgr0
  if [ "$success" = "0" ]; then
    printf "$(tput setaf 2)[%7s]\n" "success"
  elif [[ "$(echo $res | jq -r .collection.error.message)" == *"already"* ]]; then
    printf "$(tput setaf 5)[%7s]\n" "already"
  else
    printf "$(tput setaf 1)[%7s]\n" "failure"
  fi
done
tput sgr0
rm $descriptor_file

```