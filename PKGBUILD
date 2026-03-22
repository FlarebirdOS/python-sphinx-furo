pkgname=python-sphinx-furo
pkgver=2025.12.19
pkgrel=1
pkgdesc="Clean customizable documentation theme for Sphinx"
arch=('x86_64')
url="https://github.com/pradyunsg/furo"
license=('MIT')
depends=(
    'python-accessible-pygments'
    'python-beautifulsoup4'
    'python-pygments'
    'python-sphinx-basic-ng'
)
# makedepends=(
#     'expac'
#     'git'
#     'nodejs-lts-iron'
#     'npm'
#     'python-build'
#     'python-flit-core'
#     'python-installer'
#     'python-sphinx-theme-builder'
# )
makedepends=(
    'git'
    'python-build'
    'python-flit-core'
    'python-installer'
)
source=(git+ssh://git@github.com/pradyunsg/furo.git#tag=${pkgver})
sha256sums=(f03c5f6705d092417296469a36c10feda0be9d359762553e3869bca4e0c24637)

prepare() {
    cd furo

    # backend
    sed -i 's/build-backend = "sphinx_theme_builder"/build-backend = "flit_core.buildapi"/' pyproject.toml

    # requires 整行替换
    sed -i 's/^requires = .*/requires = ["flit-core>=3.2,<4"]/g' pyproject.toml
}

build() {
    cd furo

    # STB_USE_SYSTEM_NODE=true python3 -m build -nw
    export STB_DISABLE_NODEENV=1
    export STB_SKIP_BUILD=1

    python3 -m build --wheel --no-isolation
}

package() {
    cd furo

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
