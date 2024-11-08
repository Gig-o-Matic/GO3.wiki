To drop/remake database:
`docker compose down -v`
This deletes the container AND the associated volume (the -v flag)
Then `docker compose up -d db` to bring it back up with an empty DB

To dump database:
`pg_dumpall -h 127.0.0.1 -p 15432 -U gig-o-matic > file.pgsql`

To ingest database dump:
`psql -U gig-o-matic -h 127.0.0.1 -p 15432 gig-o-matic < gig-o-matic-backup.pgsql`