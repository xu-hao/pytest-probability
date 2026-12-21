FROM python:3.12-slim

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /workspace

COPY pyproject.toml /tmp/pyproject.toml
COPY docs/requirements.txt /tmp/docs-requirements.txt

RUN python - <<'PY'
from pathlib import Path
import subprocess
import sys
import sysconfig
import tomllib

pyproject_path = Path("/tmp/pyproject.toml")
docs_requirements_path = Path("/tmp/docs-requirements.txt")

with pyproject_path.open("rb") as fh:
    data = tomllib.load(fh)

project = data["project"]
reqs = list(project.get("dependencies", ()))
# Pin pytest-xdist<3.9 until the loadgroup nodeid assertions are updated (#60).
reqs.extend(
    "pytest-xdist<3.9" if req == "pytest-xdist" else req
    for req in project.get("optional-dependencies", {}).get("test", ())
)
reqs.extend(data.get("build-system", {}).get("requires", ()))

subprocess.check_call(
    [
        sys.executable,
        "-m",
        "pip",
        "install",
        *reqs,
        "-r",
        str(docs_requirements_path),
    ]
)

# Register the package's source path and pytest11 entry point from pyproject.toml
# without copying repository source into the image build context.
purelib = Path(sysconfig.get_paths()["purelib"])
packages = data["tool"]["hatch"]["build"]["targets"]["wheel"]["packages"]
src_roots = sorted({str((Path("/workspace") / pkg).parent) for pkg in packages})
dist_name = project["name"].replace("-", "_")
dist_info = purelib / f"{dist_name}-{project['version']}.dist-info"
dist_info.mkdir(parents=True, exist_ok=True)
(purelib / f"{dist_name}.pth").write_text("\n".join(src_roots) + "\n", encoding="utf-8")
(dist_info / "METADATA").write_text(
    f"Metadata-Version: 2.1\nName: {project['name']}\nVersion: {project['version']}\n",
    encoding="utf-8",
)
entry_points = project.get("entry-points", {})
if entry_points:
    lines = []
    for group, mapping in entry_points.items():
        lines.append(f"[{group}]")
        for key, value in mapping.items():
            lines.append(f"{key} = {value}")
        lines.append("")
    (dist_info / "entry_points.txt").write_text("\n".join(lines), encoding="utf-8")

pyproject_path.unlink()
docs_requirements_path.unlink()
PY
