# Lab 9: Docker Volumes and Data Persistence

This lab covers creating, sharing, inspecting, persisting, and cleaning up Docker volumes on Ubuntu:

- **Task 1:** Built `volume-demo` (`VOLUME ["/myvolume1"]`), wrote data in `container1`, inspected mounts, and read data in `container2` via `--volumes-from`.
- **Task 2:** Created an anonymous volume at `/data` in `anonymous` and shared it with `container3`.
- **Task 3:** Bind-mounted `~/host` to `/data` in `hc` and verified files on the Ubuntu host.
- **Task 4:** Created and reused the `shared-data` named volume across temporary containers.
- **Task 5:** Persisted MongoDB data across container replacement (`mongodb` to `mongodb-new`) using `mongo-data`.
- **Task 6:** Inspected volume mount points and `_data` directories, checked container dependencies, removed `shared-data`, and ran `docker volume prune`.

## Deliverables
- `Lab9_Solution.pdf`
- `task1/Dockerfile`
- `screenshots/`
