## Step 1: If you want to transffer file drop DC to DR and only /volumes/data/alf-repo-data/

rsync -avz --numeric-ids --progress --dry-run \
  root@instance-20251118-064821:/home/ketan_thombare01/volumes/data/alf-repo-data/ \
  /home/ketan_thombare01/volumes/data/alf-repo-data/
