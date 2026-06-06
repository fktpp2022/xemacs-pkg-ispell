# ispell - Spell-checking with GNU ispell.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-ispell VERSION 1.37 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_ispell "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME ispell
  VERSION 1.37
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES ""
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"
  AUTHOR_VERSION 3.6

  ELCS
    ispell.elc

  STANDARD_DOCS
)
