# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## 2026-11-03

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_storage` - `v4.0.0-dev.1`](#cached_storage---v400-dev1)

---

#### `cached_storage` - `v4.0.0-dev.1`

 - Bump "cached_storage" to `4.0.0-dev.1`.


## 2026-11-03

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query_flutter` - `v4.0.0-dev.1`](#cached_query_flutter---v400-dev1)

---

#### `cached_query_flutter` - `v4.0.0-dev.1`

 - Bump "cached_query_flutter" to `4.0.0-dev.1`.


## 2026-11-03

### Changes

---

Packages with breaking changes:

 - [`cached_query` - `v4.0.0-dev.0`](#cached_query---v400-dev0)
 - [`cached_query_flutter` - `v3.4.0-dev.1`](#cached_query_flutter---v340-dev1)
 - [`cached_storage` - `v3.3.0-dev.1`](#cached_storage---v330-dev1)

Packages with other changes:

 - There are no other changes in this release.

---

#### `cached_query` - `v4.0.0-dev.0`

 - **FEAT**: add the ability to cancel queries. ([94e54927](https://github.com/D-James-GH/cached_query/commit/94e549273f08fcd982fa98c70330f65549e4027a))
 - **FEAT**: Add provider and watch extension on build context to automatically create, listen and read a query then re-build a listener widget. ([6689d6fe](https://github.com/D-James-GH/cached_query/commit/6689d6fe3b2fc5481a1194c02827ef7e79ba9701))
 - **FEAT**: add watch query and watch infinite query. ([1d0070a9](https://github.com/D-James-GH/cached_query/commit/1d0070a95d2ab70a0072714141b20df0dafa79c2))
 - **FEAT**: retrying for queries and infinite queries. ([8195c58c](https://github.com/D-James-GH/cached_query/commit/8195c58c75e703b5878ab06b6aaf7d288b4f8451))
 - **BREAKING** **FEAT**: update to melos v7 & upgrade flutter version. ([c02c67c2](https://github.com/D-James-GH/cached_query/commit/c02c67c29039872e6039ed9b2d225adc635f1478))

#### `cached_query_flutter` - `v3.4.0-dev.1`

 - **FEAT**: Add provider and watch extension on build context to automatically create, listen and read a query then re-build a listener widget. ([6689d6fe](https://github.com/D-James-GH/cached_query/commit/6689d6fe3b2fc5481a1194c02827ef7e79ba9701))
 - **FEAT**: add watch query and watch infinite query. ([1d0070a9](https://github.com/D-James-GH/cached_query/commit/1d0070a95d2ab70a0072714141b20df0dafa79c2))
 - **FEAT**: retrying for queries and infinite queries. ([8195c58c](https://github.com/D-James-GH/cached_query/commit/8195c58c75e703b5878ab06b6aaf7d288b4f8451))
 - **FEAT**: Add provider and watch extension on build context to automatically create, listen and read a query then re-build a listener widget. ([86772386](https://github.com/D-James-GH/cached_query/commit/86772386ff3140549dd4669eec41b5a8efc151e3))
 - **FEAT**: add watch query and watch infinite query. ([86d53f45](https://github.com/D-James-GH/cached_query/commit/86d53f450e2fc76f81f49228a7405fcb45d397ad))
 - **FEAT**: retrying for queries and infinite queries. ([613db689](https://github.com/D-James-GH/cached_query/commit/613db6898e6bd580c5685f8177bea14ed450f3af))
 - **FEAT**: retrying for queries and infinite queries. ([8c93ddf8](https://github.com/D-James-GH/cached_query/commit/8c93ddf858d76cf81bac38832e4e8586212c7825))
 - **FEAT**: update to melos v7. ([b0295e6e](https://github.com/D-James-GH/cached_query/commit/b0295e6e42e85ec83361eab5d7f1ca235c077254))
 - **BREAKING** **FEAT**: update to melos v7 & upgrade flutter version. ([c02c67c2](https://github.com/D-James-GH/cached_query/commit/c02c67c29039872e6039ed9b2d225adc635f1478))

#### `cached_storage` - `v3.3.0-dev.1`

 - **FEAT**: retrying for queries and infinite queries. ([8195c58c](https://github.com/D-James-GH/cached_query/commit/8195c58c75e703b5878ab06b6aaf7d288b4f8451))
 - **FEAT**: retrying for queries and infinite queries. ([613db689](https://github.com/D-James-GH/cached_query/commit/613db6898e6bd580c5685f8177bea14ed450f3af))
 - **FEAT**: retrying for queries and infinite queries. ([8c93ddf8](https://github.com/D-James-GH/cached_query/commit/8c93ddf858d76cf81bac38832e4e8586212c7825))
 - **FEAT**: update to melos v7. ([b0295e6e](https://github.com/D-James-GH/cached_query/commit/b0295e6e42e85ec83361eab5d7f1ca235c077254))
 - **BREAKING** **FEAT**: update to melos v7 & upgrade flutter version. ([c02c67c2](https://github.com/D-James-GH/cached_query/commit/c02c67c29039872e6039ed9b2d225adc635f1478))


## 2026-10-30

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.7.1`](#cached_query---v371)
 - [`cached_query_flutter` - `v3.4.1`](#cached_query_flutter---v341)
 - [`cached_storage` - `v3.3.1`](#cached_storage---v331)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_query_flutter` - `v3.4.1`
 - `cached_storage` - `v3.3.1`

---

#### `cached_query` - `v3.7.1`

 - **FIX**: keep a query invalidated when its refetch fails ([#102](https://github.com/D-James-GH/cached_query/issues/102)). ([c28c464c](https://github.com/D-James-GH/cached_query/commit/c28c464cb9487bc378ad2ce0b5625f1e336c14f5))
 - **FIX**: don't leak the delete timer when a query is fetched while inactive ([#101](https://github.com/D-James-GH/cached_query/issues/101)). ([e8d8c53b](https://github.com/D-James-GH/cached_query/commit/e8d8c53b045b36fc982ffebeb3436afa4c5dba81))



## 2026-06-12

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.7.0-dev.0`](#cached_query---v370-dev0)
 - [`cached_query_flutter` - `v3.4.0-dev.0`](#cached_query_flutter---v340-dev0)
 - [`cached_storage` - `v3.3.0-dev.0`](#cached_storage---v330-dev0)

---

#### `cached_query` - `v3.7.0-dev.0`

 - **FEAT**: Add provider and watch extension on build context to automatically create, listen and read a query then re-build a listener widget. ([86772386](https://github.com/D-James-GH/cached_query/commit/86772386ff3140549dd4669eec41b5a8efc151e3))
 - **FEAT**: add watch query and watch infinite query. ([86d53f45](https://github.com/D-James-GH/cached_query/commit/86d53f450e2fc76f81f49228a7405fcb45d397ad))
 - **FEAT**: retrying for queries and infinite queries. ([8c93ddf8](https://github.com/D-James-GH/cached_query/commit/8c93ddf858d76cf81bac38832e4e8586212c7825))
 - **FEAT**: update to melos v7. ([b0295e6e](https://github.com/D-James-GH/cached_query/commit/b0295e6e42e85ec83361eab5d7f1ca235c077254))

#### `cached_query_flutter` - `v3.4.0-dev.0`

 - **FEAT**: Add provider and watch extension on build context to automatically create, listen and read a query then re-build a listener widget. ([86772386](https://github.com/D-James-GH/cached_query/commit/86772386ff3140549dd4669eec41b5a8efc151e3))
 - **FEAT**: add watch query and watch infinite query. ([86d53f45](https://github.com/D-James-GH/cached_query/commit/86d53f450e2fc76f81f49228a7405fcb45d397ad))
 - **FEAT**: retrying for queries and infinite queries. ([8c93ddf8](https://github.com/D-James-GH/cached_query/commit/8c93ddf858d76cf81bac38832e4e8586212c7825))
 - **FEAT**: update to melos v7. ([b0295e6e](https://github.com/D-James-GH/cached_query/commit/b0295e6e42e85ec83361eab5d7f1ca235c077254))

#### `cached_storage` - `v3.3.0-dev.0`

 - **FEAT**: retrying for queries and infinite queries. ([8c93ddf8](https://github.com/D-James-GH/cached_query/commit/8c93ddf858d76cf81bac38832e4e8586212c7825))
 - **FEAT**: update to melos v7. ([b0295e6e](https://github.com/D-James-GH/cached_query/commit/b0295e6e42e85ec83361eab5d7f1ca235c077254))


## 2026-05-17

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.7.0`](#cached_query---v370)
- [`cached_query_flutter` - `v3.4.0`](#cached_query_flutter---v340)
- [`cached_storage` - `v3.3.0`](#cached_storage---v330)

---

#### `cached_query` - `v3.7.0`

- **FEAT**: retrying for queries and infinite queries. ([613db689](https://github.com/D-James-GH/cached_query/commit/613db6898e6bd580c5685f8177bea14ed450f3af))

#### `cached_query_flutter` - `v3.4.0`

- **FEAT**: retrying for queries and infinite queries. ([613db689](https://github.com/D-James-GH/cached_query/commit/613db6898e6bd580c5685f8177bea14ed450f3af))

#### `cached_storage` - `v3.3.0`

- **FEAT**: retrying for queries and infinite queries. ([613db689](https://github.com/D-James-GH/cached_query/commit/613db6898e6bd580c5685f8177bea14ed450f3af))

## 2026-04-28

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.6.0`](#cached_query---v360)
 - [`cached_query_flutter` - `v3.3.7`](#cached_query_flutter---v337)
 - [`cached_storage` - `v3.2.7`](#cached_storage---v327)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_query_flutter` - `v3.3.7`
 - `cached_storage` - `v3.2.7`

---

#### `cached_query` - `v3.6.0`

 - **FEAT**: allowing query cache to be passed to mutation. ([af8bd3ca](https://github.com/D-James-GH/cached_query/commit/af8bd3ca4f0d53155e1f419add3f545b87742f28))


## 2026-03-06

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.5.1`](#cached_query---v351)
 - [`cached_query_flutter` - `v3.3.6`](#cached_query_flutter---v336)
 - [`cached_storage` - `v3.2.6`](#cached_storage---v326)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_query_flutter` - `v3.3.6`
 - `cached_storage` - `v3.2.6`

---

#### `cached_query` - `v3.5.1`

 - **FIX**: can't change polling interval without downgrading generic type. ([4daa10e1](https://github.com/D-James-GH/cached_query/commit/4daa10e1b0249dc178bf1a940529bb3932c6d9fd))


## 2026-02-25

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.5.0`](#cached_query---v350)
 - [`cached_query_flutter` - `v3.3.5`](#cached_query_flutter---v335)
 - [`cached_storage` - `v3.2.5`](#cached_storage---v325)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_query_flutter` - `v3.3.5`
 - `cached_storage` - `v3.2.5`

---

#### `cached_query` - `v3.5.0`

 - **FIX**: analysis issue. ([7b0409b4](https://github.com/D-James-GH/cached_query/commit/7b0409b4aef525f7cfe87eba6f35599b42834174))
 - **FIX**: state is updated and visible in the observers. ([9a1f3e1a](https://github.com/D-James-GH/cached_query/commit/9a1f3e1a0fa32dea1e17cc1f99a939fef05fba2d))
 - **FEAT**: allow getting the error on mutation base state. ([4f37225b](https://github.com/D-James-GH/cached_query/commit/4f37225b2f55d75f368d640891217080fd9828eb))


## 2026-02-12

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.4.1`](#cached_query---v341)
 - [`cached_query_flutter` - `v3.3.4`](#cached_query_flutter---v334)
 - [`cached_storage` - `v3.2.4`](#cached_storage---v324)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_query_flutter` - `v3.3.4`
 - `cached_storage` - `v3.2.4`

---

#### `cached_query` - `v3.4.1`

 - **FIX**: late initialization error ([#97](https://github.com/D-James-GH/cached_query/issues/97)). ([8c02a72f](https://github.com/D-James-GH/cached_query/commit/8c02a72fbda0e6c405abb54a71e0458a93afb562))


## 2026-01-04

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.4.0`](#cached_query---v340)
 - [`cached_query_flutter` - `v3.3.3`](#cached_query_flutter---v333)
 - [`cached_storage` - `v3.2.3`](#cached_storage---v323)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_query_flutter` - `v3.3.3`
 - `cached_storage` - `v3.2.3`

---

#### `cached_query` - `v3.4.0`

 - **FEAT**: add previous page fetch. ([903481da](https://github.com/D-James-GH/cached_query/commit/903481da17a8863ad9b8aa8aa3357edaae9d46f1))
 - **DOCS**: update for previous page. ([d7d44c6c](https://github.com/D-James-GH/cached_query/commit/d7d44c6c5c7c1e0219653c1b8622132aa698dab1))
 - **DOCS**: cached_query - replace refetchDuration with staleDuration on documentation ([#93](https://github.com/D-James-GH/cached_query/issues/93)). ([9dfa8d2a](https://github.com/D-James-GH/cached_query/commit/9dfa8d2a12c1e237fe8d80d1714fd32a37d82f75))
 - **DOCS**: correct default value for storeQuery in GlobalQueryConfig documentation ([#92](https://github.com/D-James-GH/cached_query/issues/92)). ([72a4938a](https://github.com/D-James-GH/cached_query/commit/72a4938a7040ab083ff040c148425e6f91e1b00b))


## 2025-12-19

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.3.2`](#cached_query---v332)
 - [`cached_query_flutter` - `v3.3.2`](#cached_query_flutter---v332)
 - [`cached_storage` - `v3.2.2`](#cached_storage---v322)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_query_flutter` - `v3.3.2`
 - `cached_storage` - `v3.2.2`

---

#### `cached_query` - `v3.3.2`

 - **FIX**: devtools not working on 3.2.0+. ([7fa8e984](https://github.com/D-James-GH/cached_query/commit/7fa8e984629530a2925153b7a255a307eed01470))


## 2025-11-26

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.3.1`](#cached_query---v331)
 - [`cached_query_flutter` - `v3.3.1`](#cached_query_flutter---v331)
 - [`cached_storage` - `v3.2.1`](#cached_storage---v321)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_query_flutter` - `v3.3.1`
 - `cached_storage` - `v3.2.1`

---

#### `cached_query` - `v3.3.1`

 - **FIX**: resume null check error. ([87c9cad6](https://github.com/D-James-GH/cached_query/commit/87c9cad6c903b5c6eaf93fa42c9bc769b4ed327b))


## 2025-11-25

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.3.0`](#cached_query---v330)
 - [`cached_query_flutter` - `v3.3.0`](#cached_query_flutter---v330)
 - [`cached_storage` - `v3.2.0`](#cached_storage---v320)

---

#### `cached_query` - `v3.3.0`

 - **REFACTOR**: add toString to infiniteQueryData. ([166814cd](https://github.com/D-James-GH/cached_query/commit/166814cd2ca8d6d04b284720e61e68f1d0f8be02))
 - **REFACTOR**: add better printing to infinite query status. ([71a746f9](https://github.com/D-James-GH/cached_query/commit/71a746f9ae27292cfd485eb3061501dea8579d8a))
 - **FEAT**: add polling interval config. ([fe9e8384](https://github.com/D-James-GH/cached_query/commit/fe9e8384774719ea669ad8e922e84c07e83cb775))

#### `cached_query_flutter` - `v3.3.0`

 - **FEAT**: add polling interval config. ([fe9e8384](https://github.com/D-James-GH/cached_query/commit/fe9e8384774719ea669ad8e922e84c07e83cb775))

#### `cached_storage` - `v3.2.0`

 - **FEAT**: add polling interval config. ([fe9e8384](https://github.com/D-James-GH/cached_query/commit/fe9e8384774719ea669ad8e922e84c07e83cb775))


## 2025-11-23

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.2.0`](#cached_query---v320)
 - [`cached_query_flutter` - `v3.2.0`](#cached_query_flutter---v320)
 - [`cached_storage` - `v3.1.0`](#cached_storage---v310)

---

#### `cached_query` - `v3.2.0`

 - **FIX**: make controller updates sycronous to fix infinitequery getNextPage return result being out of sync. ([16a867e4](https://github.com/D-James-GH/cached_query/commit/16a867e42fe5ac0607c9a21ff8fd80539104a61e))
 - **FEAT**: setQueryData creates a query if non exists. ([07c38e29](https://github.com/D-James-GH/cached_query/commit/07c38e297c636634b6df6cf9c83a733541ba2457))
 - **DOCS**: add setQueryData to docs. ([90bc0822](https://github.com/D-James-GH/cached_query/commit/90bc0822d5fbc8d6499f7bce513d36a4ef971ed3))

#### `cached_query_flutter` - `v3.2.0`

 - **FEAT**: setQueryData creates a query if non exists. ([07c38e29](https://github.com/D-James-GH/cached_query/commit/07c38e297c636634b6df6cf9c83a733541ba2457))

#### `cached_storage` - `v3.1.0`

 - **FEAT**: setQueryData creates a query if non exists. ([07c38e29](https://github.com/D-James-GH/cached_query/commit/07c38e297c636634b6df6cf9c83a733541ba2457))


## 2025-11-12

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.1.0`](#cached_query---v310)
 - [`cached_query_flutter` - `v3.1.0`](#cached_query_flutter---v310)
 - [`cached_storage` - `v3.0.4`](#cached_storage---v304)

Packages graduated to a stable release (see pre-releases prior to the stable version for changelog entries):

 - `cached_query` - `v3.1.0`
 - `cached_query_flutter` - `v3.1.0`
 - `cached_storage` - `v3.0.4`

---

#### `cached_query` - `v3.1.0`

#### `cached_query_flutter` - `v3.1.0`

#### `cached_storage` - `v3.0.4`


## 2025-11-09

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.1.0-dev.0`](#cached_query---v310-dev0)
 - [`cached_query_flutter` - `v3.1.0-dev.0`](#cached_query_flutter---v310-dev0)
 - [`cached_storage` - `v3.0.4-dev.0`](#cached_storage---v304-dev0)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_storage` - `v3.0.4-dev.0`

---

#### `cached_query` - `v3.1.0-dev.0`

 - **FEAT**: allow for changing of config by having multiple queries attaching to one controller ([#88](https://github.com/D-James-GH/cached_query/issues/88)). ([fecf0f4a](https://github.com/D-James-GH/cached_query/commit/fecf0f4a2ed53460bf70b8da64044cecac994c9b))

#### `cached_query_flutter` - `v3.1.0-dev.0`

 - **FEAT**: allow for changing of config by having multiple queries attaching to one controller ([#88](https://github.com/D-James-GH/cached_query/issues/88)). ([fecf0f4a](https://github.com/D-James-GH/cached_query/commit/fecf0f4a2ed53460bf70b8da64044cecac994c9b))


## 2025-11-09

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query_flutter` - `v3.0.4`](#cached_query_flutter---v304)

---

#### `cached_query_flutter` - `v3.0.4`

 - **FIX**: update connectivity dep. ([d61dc4b6](https://github.com/D-James-GH/cached_query/commit/d61dc4b6350f9802fb1d21de7683eec6d908d501))


## 2025-10-21

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.0.3`](#cached_query---v303)
 - [`cached_query_flutter` - `v3.0.3`](#cached_query_flutter---v303)
 - [`cached_storage` - `v3.0.3`](#cached_storage---v303)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_query_flutter` - `v3.0.3`
 - `cached_storage` - `v3.0.3`

---

#### `cached_query` - `v3.0.3`

 - **FIX**: added dispose to clean up pending timers. ([8ee29b1d](https://github.com/D-James-GH/cached_query/commit/8ee29b1dd9fb4e55552b03202b973ebcfa944d64))


## 2025-10-20

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.0.2`](#cached_query---v302)
 - [`cached_query_flutter` - `v3.0.2`](#cached_query_flutter---v302)
 - [`cached_storage` - `v3.0.2`](#cached_storage---v302)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `cached_storage` - `v3.0.2`

---

#### `cached_query` - `v3.0.2`

 - **DOCS**: remove warning for rethrow, this should not effect state management since 3.0.0. ([6b966d8d](https://github.com/D-James-GH/cached_query/commit/6b966d8d59968659b43e10267ec980599f21ed68))

#### `cached_query_flutter` - `v3.0.2`

 - **FIX**: Check if query has active listeners before refetching on resume or connection ([#86](https://github.com/D-James-GH/cached_query/issues/86)). ([b09ab4c6](https://github.com/D-James-GH/cached_query/commit/b09ab4c65055f9dfe41dbf9cb6fef920aed24825))


## 2025-09-06

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`cached_query` - `v3.0.1`](#cached_query---v301)
 - [`cached_query_flutter` - `v3.0.1`](#cached_query_flutter---v301)
 - [`cached_storage` - `v3.0.1`](#cached_storage---v301)

---

#### `cached_query` - `v3.0.1`

 - **FIX**: errors for version 3 in readme. ([4b6029ca](https://github.com/D-James-GH/cached_query/commit/4b6029caaeb9f8ac4683d97d13be0442b4bac997))

#### `cached_query_flutter` - `v3.0.1`

 - **FIX**: errors for version 3 in readme. ([4b6029ca](https://github.com/D-James-GH/cached_query/commit/4b6029caaeb9f8ac4683d97d13be0442b4bac997))

#### `cached_storage` - `v3.0.1`

 - **FIX**: errors for version 3 in readme. ([4b6029ca](https://github.com/D-James-GH/cached_query/commit/4b6029caaeb9f8ac4683d97d13be0442b4bac997))


## 2025-09-06

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0`](#cached_query---v300)
- [`cached_query_flutter` - `v3.0.0`](#cached_query_flutter---v300)
- [`cached_storage` - `v3.0.0`](#cached_storage---v300)

Packages with other changes:

- There are no other changes in this release.

Packages graduated to a stable release (see pre-releases prior to the stable version for changelog entries):

- `cached_query` - `v3.0.0`
- `cached_query_flutter` - `v3.0.0`
- `cached_storage` - `v3.0.0`

---

#### `cached_query` - `v3.0.0`

#### `cached_query_flutter` - `v3.0.0`

#### `cached_storage` - `v3.0.0`

## 2025-08-29

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0-dev.19`](#cached_query---v300-dev19)
- [`cached_query_flutter` - `v3.0.0-dev.19`](#cached_query_flutter---v300-dev19)

Packages with other changes:

- [`cached_storage` - `v3.0.0-dev.19`](#cached_storage---v300-dev19)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v3.0.0-dev.19`

---

#### `cached_query` - `v3.0.0-dev.19`

- **FEAT**: update name of pageParams to args. ([0808f615](https://github.com/D-James-GH/cached_query/commit/0808f61505e6a608cc5dd0aa844c01831daaab3e))
- **BREAKING** **FEAT**: make refetchDuration staleDuration for more clarity. ([e52d72fa](https://github.com/D-James-GH/cached_query/commit/e52d72fa80b86842aa207a7d42781d395a540ba5))

#### `cached_query_flutter` - `v3.0.0-dev.19`

- **BREAKING** **FEAT**: make refetchDuration staleDuration for more clarity. ([e52d72fa](https://github.com/D-James-GH/cached_query/commit/e52d72fa80b86842aa207a7d42781d395a540ba5))

## 2025-08-18

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0-dev.18`](#cached_query---v300-dev18)
- [`cached_query_flutter` - `v3.0.0-dev.18`](#cached_query_flutter---v300-dev18)

Packages with other changes:

- [`cached_storage` - `v3.0.0-dev.18`](#cached_storage---v300-dev18)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v3.0.0-dev.18`

---

#### `cached_query` - `v3.0.0-dev.18`

- **BREAKING** **FEAT**: change name of mutation funciton to mutationFn for clarity. ([f91ed15d](https://github.com/D-James-GH/cached_query/commit/f91ed15db13e22a5fa105478a3d76e89985f2ac4))

#### `cached_query_flutter` - `v3.0.0-dev.18`

- **BREAKING** **FEAT**: change name of mutation funciton to mutationFn for clarity. ([f91ed15d](https://github.com/D-James-GH/cached_query/commit/f91ed15db13e22a5fa105478a3d76e89985f2ac4))

## 2025-06-21

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0-dev.16`](#cached_query---v300-dev16)

Packages with other changes:

- [`cached_query_flutter` - `v3.0.0-dev.16`](#cached_query_flutter---v300-dev16)
- [`cached_storage` - `v3.0.0-dev.16`](#cached_storage---v300-dev16)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v3.0.0-dev.16`
- `cached_storage` - `v3.0.0-dev.16`

---

#### `cached_query` - `v3.0.0-dev.16`

- **BREAKING** **FEAT**: change mutation state to sealed classes. ([5ea683a6](https://github.com/D-James-GH/cached_query/commit/5ea683a646c566b0e127a145cd7b39addbfda3f9))

## 2025-06-19

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0-dev.15`](#cached_query---v300-dev15)
- [`cached_query_flutter` - `v3.0.0-dev.15`](#cached_query_flutter---v300-dev15)

Packages with other changes:

- [`cached_storage` - `v3.0.0-dev.15`](#cached_storage---v300-dev15)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v3.0.0-dev.15`

---

#### `cached_query` - `v3.0.0-dev.15`

- **REFACTOR**: change name of infinite refetch function to onpagerefetched. ([756cdaf4](https://github.com/D-James-GH/cached_query/commit/756cdaf4cf1c933b98020b583854dc0947577819))
- **DOCS**: update full example. ([1f653adb](https://github.com/D-James-GH/cached_query/commit/1f653adb2ddfc1f66ff8de0c9ad4d2cd067ff45d))
- **BREAKING** **REFACTOR**: change type params of get query to a query rather than state. ([f62e5eec](https://github.com/D-James-GH/cached_query/commit/f62e5eec0160345714c2b26b7a07654d1eac5654))

#### `cached_query_flutter` - `v3.0.0-dev.15`

- **BREAKING** **REFACTOR**: change type params of get query to a query rather than state. ([f62e5eec](https://github.com/D-James-GH/cached_query/commit/f62e5eec0160345714c2b26b7a07654d1eac5654))

## 2025-05-21

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.14`](#cached_query---v300-dev14)
- [`cached_query_flutter` - `v3.0.0-dev.14`](#cached_query_flutter---v300-dev14)
- [`cached_storage` - `v3.0.0-dev.14`](#cached_storage---v300-dev14)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v3.0.0-dev.14`

---

#### `cached_query` - `v3.0.0-dev.14`

- **FEAT**: expose check connection. ([3e8f6bbf](https://github.com/D-James-GH/cached_query/commit/3e8f6bbff701ee70ad2815c7457a0ddb1477040c))

#### `cached_query_flutter` - `v3.0.0-dev.14`

- **FEAT**: expose check connection. ([3e8f6bbf](https://github.com/D-James-GH/cached_query/commit/3e8f6bbff701ee70ad2815c7457a0ddb1477040c))

## 2025-05-16

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.13`](#cached_query---v300-dev13)
- [`cached_query_flutter` - `v3.0.0-dev.13`](#cached_query_flutter---v300-dev13)
- [`cached_storage` - `v3.0.0-dev.13`](#cached_storage---v300-dev13)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v3.0.0-dev.13`
- `cached_storage` - `v3.0.0-dev.13`

---

#### `cached_query` - `v3.0.0-dev.13`

- **FIX**: infinite query invalidate not working. ([1883bdd7](https://github.com/D-James-GH/cached_query/commit/1883bdd70f80c122e40c6e09a7f28b282cd546e5))

## 2025-05-16

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.12`](#cached_query---v300-dev12)
- [`cached_query_flutter` - `v3.0.0-dev.12`](#cached_query_flutter---v300-dev12)
- [`cached_storage` - `v3.0.0-dev.12`](#cached_storage---v300-dev12)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v3.0.0-dev.12`
- `cached_storage` - `v3.0.0-dev.12`

---

#### `cached_query` - `v3.0.0-dev.12`

- **FEAT**: added convenience methods to infinite query data. ([fec46348](https://github.com/D-James-GH/cached_query/commit/fec4634852ba92cb86904fd47d4ecfa7cd568a87))

## 2025-05-16

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0-dev.11`](#cached_query---v300-dev11)
- [`cached_query_flutter` - `v3.0.0-dev.11`](#cached_query_flutter---v300-dev11)

Packages with other changes:

- [`cached_storage` - `v3.0.0-dev.11`](#cached_storage---v300-dev11)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v3.0.0-dev.11`

---

#### `cached_query` - `v3.0.0-dev.11`

- **BREAKING** **REFACTOR**: merge QueryBase and Cacheable so queries only extend one sealed class. ([33d8566d](https://github.com/D-James-GH/cached_query/commit/33d8566dca472e236019de34110945a03eab3cd1))

#### `cached_query_flutter` - `v3.0.0-dev.11`

- **FEAT**: expose the connetion state for flutter apps. ([334f25c9](https://github.com/D-James-GH/cached_query/commit/334f25c92d4a332a7c6fb01b9c3be858b3660bda))
- **BREAKING** **REFACTOR**: merge QueryBase and Cacheable so queries only extend one sealed class. ([33d8566d](https://github.com/D-James-GH/cached_query/commit/33d8566dca472e236019de34110945a03eab3cd1))

## 2025-05-12

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0-dev.10`](#cached_query---v300-dev10)
- [`cached_query_flutter` - `v3.0.0-dev.10`](#cached_query_flutter---v300-dev10)

Packages with other changes:

- [`cached_storage` - `v3.0.0-dev.10`](#cached_storage---v300-dev10)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v3.0.0-dev.10`

---

#### `cached_query` - `v3.0.0-dev.10`

- **FIX**: observer not supported in new architecture. Multiple fixes for tests. ([5716dd84](https://github.com/D-James-GH/cached_query/commit/5716dd84b555636488dd481f09ddbd5850b3ab60))
- **FIX**: use initial fetch flag inside fetch. ([74cdd2ab](https://github.com/D-James-GH/cached_query/commit/74cdd2abc547f40980c7e06e58553f10790c3d92))
- **BREAKING** **REFACTOR**: Have different global and query config objects. ([ec9cae10](https://github.com/D-James-GH/cached_query/commit/ec9cae10b48e4f32e2421cd094b0b814d127e897))

#### `cached_query_flutter` - `v3.0.0-dev.10`

- **FIX**: observer not supported in new architecture. Multiple fixes for tests. ([5716dd84](https://github.com/D-James-GH/cached_query/commit/5716dd84b555636488dd481f09ddbd5850b3ab60))
- **BREAKING** **REFACTOR**: Have different global and query config objects. ([ec9cae10](https://github.com/D-James-GH/cached_query/commit/ec9cae10b48e4f32e2421cd094b0b814d127e897))

## 2025-03-12

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0-dev.9`](#cached_query---v300-dev9)
- [`cached_query_flutter` - `v3.0.0-dev.9`](#cached_query_flutter---v300-dev9)

Packages with other changes:

- [`cached_storage` - `v3.0.0-dev.9`](#cached_storage---v300-dev9)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v3.0.0-dev.9`

---

#### `cached_query` - `v3.0.0-dev.9`

- **REFACTOR**: add equlaity to stored query. ([2c4eaa12](https://github.com/D-James-GH/cached_query/commit/2c4eaa1272bd881a9f98ed155de319ccfe0b95b0))
- **BREAKING** **REFACTOR**: Rename QueryBase to QueryController. QueryBase is now just a sealed class extended by Query and InfiniteQuery. This is to allow for more specific typing of QueryController if needed without requiring observers to change. ([5dfc7611](https://github.com/D-James-GH/cached_query/commit/5dfc7611c99bb33d459d75e1716d8859fbe9560c))

#### `cached_query_flutter` - `v3.0.0-dev.9`

- **BREAKING** **REFACTOR**: Rename QueryBase to QueryController. QueryBase is now just a sealed class extended by Query and InfiniteQuery. This is to allow for more specific typing of QueryController if needed without requiring observers to change. ([5dfc7611](https://github.com/D-James-GH/cached_query/commit/5dfc7611c99bb33d459d75e1716d8859fbe9560c))

## 2025-03-01

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.8`](#cached_query---v300-dev8)
- [`cached_query_flutter` - `v3.0.0-dev.8`](#cached_query_flutter---v300-dev8)
- [`cached_storage` - `v3.0.0-dev.8`](#cached_storage---v300-dev8)

---

#### `cached_query` - `v3.0.0-dev.8`

- **REFACTOR**: remove mocks in cached query tests. ([bad90bfb](https://github.com/D-James-GH/cached_query/commit/bad90bfb007a6b3964f353ca7bd106974ea8a4c6))

#### `cached_query_flutter` - `v3.0.0-dev.8`

- **REFACTOR**: remove mocks in cached query tests. ([bad90bfb](https://github.com/D-James-GH/cached_query/commit/bad90bfb007a6b3964f353ca7bd106974ea8a4c6))

#### `cached_storage` - `v3.0.0-dev.8`

- **REFACTOR**: remove mocks in cached query tests. ([bad90bfb](https://github.com/D-James-GH/cached_query/commit/bad90bfb007a6b3964f353ca7bd106974ea8a4c6))

## 2025-03-01

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.7`](#cached_query---v300-dev7)
- [`cached_query_flutter` - `v3.0.0-dev.7`](#cached_query_flutter---v300-dev7)
- [`cached_storage` - `v3.0.0-dev.7`](#cached_storage---v300-dev7)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v3.0.0-dev.7`
- `cached_storage` - `v3.0.0-dev.7`

---

#### `cached_query` - `v3.0.0-dev.7`

- **REFACTOR**: move more core logic to query base. ([3a266f79](https://github.com/D-James-GH/cached_query/commit/3a266f79d00e02c79055d7ff3f2ea5e84b9031ad))

## 2025-02-19

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.6`](#cached_query---v300-dev6)
- [`cached_query_flutter` - `v3.0.0-dev.6`](#cached_query_flutter---v300-dev6)
- [`cached_storage` - `v3.0.0-dev.6`](#cached_storage---v300-dev6)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v3.0.0-dev.6`

---

#### `cached_query` - `v3.0.0-dev.6`

- **FEAT**: query success data is now just the type T not T?, data can still be nullable by passing T? as the generic. ([ba5e2b74](https://github.com/D-James-GH/cached_query/commit/ba5e2b74d75a9a743d2492f26e927f592dd83db4))

#### `cached_query_flutter` - `v3.0.0-dev.6`

- **FIX**: broken test. ([84c885c3](https://github.com/D-James-GH/cached_query/commit/84c885c3bd017fc34d940ed40c7cc6c3455317a7))

## 2025-02-14

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.5`](#cached_query---v300-dev5)
- [`cached_query_flutter` - `v3.0.0-dev.5`](#cached_query_flutter---v300-dev5)
- [`cached_storage` - `v3.0.0-dev.5`](#cached_storage---v300-dev5)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v3.0.0-dev.5`
- `cached_storage` - `v3.0.0-dev.5`

---

#### `cached_query` - `v3.0.0-dev.5`

- **FEAT**: add isInitialFetch to loading state. ([c3799a95](https://github.com/D-James-GH/cached_query/commit/c3799a95287804a84e2c89f309964c26bc0addfa))

## 2025-02-14

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.4`](#cached_query---v300-dev4)
- [`cached_storage` - `v3.0.0-dev.4`](#cached_storage---v300-dev4)
- [`cached_query_flutter` - `v3.0.0-dev.4`](#cached_query_flutter---v300-dev4)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v3.0.0-dev.4`

---

#### `cached_query` - `v3.0.0-dev.4`

- **FIX**: change page params in infinite query to not nullable. ([c95b6cd1](https://github.com/D-James-GH/cached_query/commit/c95b6cd1a9739614994aa2ca5b5470a5d3409c8d))

#### `cached_storage` - `v3.0.0-dev.4`

- **FEAT**(storage): remove stored queries after expiry. ([885f874b](https://github.com/D-James-GH/cached_query/commit/885f874b165566a13cae115c26bfd478334270fe))

## 2025-01-25

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.3`](#cached_query---v300-dev3)
- [`cached_query_flutter` - `v3.0.0-dev.3`](#cached_query_flutter---v300-dev3)
- [`cached_storage` - `v3.0.0-dev.3`](#cached_storage---v300-dev3)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v3.0.0-dev.3`

---

#### `cached_query` - `v3.0.0-dev.3`

- **FEAT**: invalidating a query will, by default, refetch active queries. ([d63579f5](https://github.com/D-James-GH/cached_query/commit/d63579f57b73442ccafcb9b3f94188a85e95198d))

#### `cached_query_flutter` - `v3.0.0-dev.3`

- **FEAT**: invalidating a query will, by default, refetch active queries. ([d63579f5](https://github.com/D-James-GH/cached_query/commit/d63579f57b73442ccafcb9b3f94188a85e95198d))

## 2025-01-24

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0-dev.2`](#cached_query---v300-dev2)
- [`cached_query_flutter` - `v3.0.0-dev.2`](#cached_query_flutter---v300-dev2)
- [`cached_storage` - `v3.0.0-dev.2`](#cached_storage---v300-dev2)

Packages with other changes:

- There are no other changes in this release.

---

#### `cached_query` - `v3.0.0-dev.2`

- **REFACTOR**: remove unnecessary infinite query fetch params. ([0304a6c3](https://github.com/D-James-GH/cached_query/commit/0304a6c3dd801af02a842ca832cba54abe19fdb3))
- **REFACTOR**: infinite query ready for direction. ([fabc2476](https://github.com/D-James-GH/cached_query/commit/fabc2476271b7d007d0811f276bbba04d640a2ad))
- **REFACTOR**: infinite query ready for direction. ([4b456a0c](https://github.com/D-James-GH/cached_query/commit/4b456a0c9a34e5ca530b90c57907588abd327420))
- **FIX**: infinite query not fetching from storage. ([2369dc3e](https://github.com/D-James-GH/cached_query/commit/2369dc3e886375d40878cfea0cec46213c9be877))
- **FIX**: after rebasing 2.6. ([378858f9](https://github.com/D-James-GH/cached_query/commit/378858f9b0c62c9fd271d250b155b0f8f138156d))
- **FIX**: add missed part. ([8b996510](https://github.com/D-James-GH/cached_query/commit/8b99651041571cbbb2a59609010dbc08ff1de8fa))
- **FIX**: add missed part. ([a137276d](https://github.com/D-James-GH/cached_query/commit/a137276daf213cf1de9c29e98b78a57f930177b8))
- **FEAT**: update devtools for 3. ([f462df2b](https://github.com/D-James-GH/cached_query/commit/f462df2b5df460dfa47d41a576aa32af7feee5d9))
- **FEAT**: add emit to setstate. ([5a7e2340](https://github.com/D-James-GH/cached_query/commit/5a7e2340bed4facc8178a0cd5b57b962a4d70477))
- **FEAT**: update devtools for 3. ([352c43b4](https://github.com/D-James-GH/cached_query/commit/352c43b47e46bd6119ba4979508ed6715099a298))
- **FEAT**: add emit to setstate. ([990aff6e](https://github.com/D-James-GH/cached_query/commit/990aff6e3a054ef0d0f33527559191bbceb0f4cc))
- **BREAKING** **FEAT**: change state to sealed classes. ([3f4030d4](https://github.com/D-James-GH/cached_query/commit/3f4030d4d3234cd4da1ee33a3305181c6f2ae6c1))
- **BREAKING** **FEAT**: remove deprecated things. ([f238b9fc](https://github.com/D-James-GH/cached_query/commit/f238b9fc3b75d30142dac77aa43515f5c72afae0))
- **BREAKING** **FEAT**: update env to 3.0.0+ and fix lints. ([e35c614b](https://github.com/D-James-GH/cached_query/commit/e35c614b0f38fa213aee1bc6e01995bcd147ebf3))
- **BREAKING** **FEAT**: change state to sealed classes. ([dcabfd41](https://github.com/D-James-GH/cached_query/commit/dcabfd416f23af4768d028b310c36e61ed51d792))
- **BREAKING** **FEAT**: remove deprecated things. ([3e68942b](https://github.com/D-James-GH/cached_query/commit/3e68942bf10cd095b9fb7dc3fda4d7fdff08eb58))
- **BREAKING** **FEAT**: update env to 3.0.0+ and fix lints. ([ff284686](https://github.com/D-James-GH/cached_query/commit/ff2846860c379fa7927066bb3c30ef29dd1ff052))

#### `cached_query_flutter` - `v3.0.0-dev.2`

- **FIX**: after rebasing 2.6. ([378858f9](https://github.com/D-James-GH/cached_query/commit/378858f9b0c62c9fd271d250b155b0f8f138156d))
- **FEAT**: update devtools for 3. ([f462df2b](https://github.com/D-James-GH/cached_query/commit/f462df2b5df460dfa47d41a576aa32af7feee5d9))
- **FEAT**: Applies shouldRefetch config to refetchCurrentQueries ([#64](https://github.com/D-James-GH/cached_query/issues/64)). ([7787bcde](https://github.com/D-James-GH/cached_query/commit/7787bcde9f0b2412b847d084f638246783395291))
- **FEAT**: update devtools for 3. ([352c43b4](https://github.com/D-James-GH/cached_query/commit/352c43b47e46bd6119ba4979508ed6715099a298))
- **BREAKING** **FEAT**: change state to sealed classes. ([3f4030d4](https://github.com/D-James-GH/cached_query/commit/3f4030d4d3234cd4da1ee33a3305181c6f2ae6c1))
- **BREAKING** **FEAT**: Merge infinite query builder and query builder so that they function the same. Deprecated InfiniteQueryBuilder. ([f4b14485](https://github.com/D-James-GH/cached_query/commit/f4b144858a7ddcc95249fcae433e0157a1a614c4))
- **BREAKING** **FEAT**: update env to 3.0.0+ and fix lints. ([e35c614b](https://github.com/D-James-GH/cached_query/commit/e35c614b0f38fa213aee1bc6e01995bcd147ebf3))
- **BREAKING** **FEAT**: change state to sealed classes. ([dcabfd41](https://github.com/D-James-GH/cached_query/commit/dcabfd416f23af4768d028b310c36e61ed51d792))
- **BREAKING** **FEAT**: Merge infinite query builder and query builder so that they function the same. Deprecated InfiniteQueryBuilder. ([5c687e76](https://github.com/D-James-GH/cached_query/commit/5c687e7630bb1edfc5abf9fcdf14d0d97d49fad3))
- **BREAKING** **FEAT**: update env to 3.0.0+ and fix lints. ([ff284686](https://github.com/D-James-GH/cached_query/commit/ff2846860c379fa7927066bb3c30ef29dd1ff052))

#### `cached_storage` - `v3.0.0-dev.2`

- **FIX**: after rebasing 2.6. ([378858f9](https://github.com/D-James-GH/cached_query/commit/378858f9b0c62c9fd271d250b155b0f8f138156d))
- **FEAT**: update devtools for 3. ([f462df2b](https://github.com/D-James-GH/cached_query/commit/f462df2b5df460dfa47d41a576aa32af7feee5d9))
- **FEAT**: update devtools for 3. ([352c43b4](https://github.com/D-James-GH/cached_query/commit/352c43b47e46bd6119ba4979508ed6715099a298))
- **BREAKING** **FEAT**: update env to 3.0.0+ and fix lints. ([e35c614b](https://github.com/D-James-GH/cached_query/commit/e35c614b0f38fa213aee1bc6e01995bcd147ebf3))
- **BREAKING** **FEAT**: update env to 3.0.0+ and fix lints. ([ff284686](https://github.com/D-James-GH/cached_query/commit/ff2846860c379fa7927066bb3c30ef29dd1ff052))

## 2025-01-14

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query_flutter` - `v2.6.0`](#cached_query_flutter---v260)

---

#### `cached_query_flutter` - `v2.6.0`

- **FEAT**: Applies shouldRefetch config to refetchCurrentQueries ([#64](https://github.com/D-James-GH/cached_query/issues/64)). ([7787bcde](https://github.com/D-James-GH/cached_query/commit/7787bcde9f0b2412b847d084f638246783395291))

## 2025-01-03

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v3.0.0-dev.1`](#cached_query---v300-dev1)
- [`cached_query_flutter` - `v3.0.0-dev.1`](#cached_query_flutter---v300-dev1)
- [`cached_storage` - `v3.0.0-dev.1`](#cached_storage---v300-dev1)

---

#### `cached_query` - `v3.0.0-dev.1`

- **FEAT**: update devtools for 3. ([352c43b4](https://github.com/D-James-GH/cached_query/commit/352c43b47e46bd6119ba4979508ed6715099a298))

#### `cached_query_flutter` - `v3.0.0-dev.1`

- **FEAT**: update devtools for 3. ([352c43b4](https://github.com/D-James-GH/cached_query/commit/352c43b47e46bd6119ba4979508ed6715099a298))

#### `cached_storage` - `v3.0.0-dev.1`

- **FEAT**: update devtools for 3. ([352c43b4](https://github.com/D-James-GH/cached_query/commit/352c43b47e46bd6119ba4979508ed6715099a298))

## 2025-01-02

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v3.0.0-dev.0`](#cached_query---v300-dev0)
- [`cached_query_flutter` - `v3.0.0-dev.0`](#cached_query_flutter---v300-dev0)
- [`cached_storage` - `v3.0.0-dev.0`](#cached_storage---v300-dev0)

Packages with other changes:

- There are no other changes in this release.

---

#### `cached_query` - `v3.0.0-dev.0`

- **REFACTOR**: infinite query ready for direction. ([4b456a0c](https://github.com/D-James-GH/cached_query/commit/4b456a0c9a34e5ca530b90c57907588abd327420))
- **FIX**: add missed part. ([a137276d](https://github.com/D-James-GH/cached_query/commit/a137276daf213cf1de9c29e98b78a57f930177b8))
- **FEAT**: add emit to setstate. ([990aff6e](https://github.com/D-James-GH/cached_query/commit/990aff6e3a054ef0d0f33527559191bbceb0f4cc))
- **BREAKING** **FEAT**: change state to sealed classes. ([dcabfd41](https://github.com/D-James-GH/cached_query/commit/dcabfd416f23af4768d028b310c36e61ed51d792))
- **BREAKING** **FEAT**: remove deprecated things. ([3e68942b](https://github.com/D-James-GH/cached_query/commit/3e68942bf10cd095b9fb7dc3fda4d7fdff08eb58))
- **BREAKING** **FEAT**: update env to 3.0.0+ and fix lints. ([ff284686](https://github.com/D-James-GH/cached_query/commit/ff2846860c379fa7927066bb3c30ef29dd1ff052))

#### `cached_query_flutter` - `v3.0.0-dev.0`

- **BREAKING** **FEAT**: change state to sealed classes. ([dcabfd41](https://github.com/D-James-GH/cached_query/commit/dcabfd416f23af4768d028b310c36e61ed51d792))
- **BREAKING** **FEAT**: Merge infinite query builder and query builder so that they function the same. Deprecated InfiniteQueryBuilder. ([5c687e76](https://github.com/D-James-GH/cached_query/commit/5c687e7630bb1edfc5abf9fcdf14d0d97d49fad3))
- **BREAKING** **FEAT**: update env to 3.0.0+ and fix lints. ([ff284686](https://github.com/D-James-GH/cached_query/commit/ff2846860c379fa7927066bb3c30ef29dd1ff052))

#### `cached_storage` - `v3.0.0-dev.0`

- **BREAKING** **FEAT**: update env to 3.0.0+ and fix lints. ([ff284686](https://github.com/D-James-GH/cached_query/commit/ff2846860c379fa7927066bb3c30ef29dd1ff052))

## 2024-12-14

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.2.0`](#cached_query---v220)
- [`cached_query_flutter` - `v2.5.0`](#cached_query_flutter---v250)
- [`cached_storage` - `v2.0.13`](#cached_storage---v2013)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v2.0.13`

---

#### `cached_query` - `v2.2.0`

- **FEAT**: change CachedQuery.instance.refetchQueries() to a future. ([047edffe](https://github.com/D-James-GH/cached_query/commit/047edffe3ce9ea6e84e101f347d5677ddc34aa39))

#### `cached_query_flutter` - `v2.5.0`

- **FEAT**: change CachedQuery.instance.refetchQueries() to a future. ([047edffe](https://github.com/D-James-GH/cached_query/commit/047edffe3ce9ea6e84e101f347d5677ddc34aa39))

## 2024-10-28

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.1.4`](#cached_query---v214)
- [`cached_query_flutter` - `v2.4.4`](#cached_query_flutter---v244)
- [`cached_storage` - `v2.0.12`](#cached_storage---v2012)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v2.0.12`

---

#### `cached_query` - `v2.1.4`

- **FIX**: manual query update > local storage & web platform check ([#55](https://github.com/D-James-GH/cached_query/issues/55)). ([1a1ac507](https://github.com/D-James-GH/cached_query/commit/1a1ac507c116f101f498a89b58c52f8ebde98134))

#### `cached_query_flutter` - `v2.4.4`

- **REFACTOR**: package update. ([22944de7](https://github.com/D-James-GH/cached_query/commit/22944de756865c7e77138a372fd20489ebae5519))
- **FIX**: manual query update > local storage & web platform check ([#55](https://github.com/D-James-GH/cached_query/issues/55)). ([1a1ac507](https://github.com/D-James-GH/cached_query/commit/1a1ac507c116f101f498a89b58c52f8ebde98134))

## 2024-10-27

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.1.3`](#cached_query---v213)
- [`cached_query_flutter` - `v2.4.3`](#cached_query_flutter---v243)
- [`cached_storage` - `v2.0.11`](#cached_storage---v2011)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v2.0.11`

---

#### `cached_query` - `v2.1.3`

- **FIX**: ignore deprecated warning for hasReachedMax. ([efbaa5c4](https://github.com/D-James-GH/cached_query/commit/efbaa5c4d9e8830d393933344520496ac12c67e5))

#### `cached_query_flutter` - `v2.4.3`

- **REFACTOR**: package update. ([22944de7](https://github.com/D-James-GH/cached_query/commit/22944de756865c7e77138a372fd20489ebae5519))

## 2024-10-27

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.1.2`](#cached_query---v212)
- [`cached_storage` - `v2.0.10`](#cached_storage---v2010)
- [`cached_query_flutter` - `v2.4.2`](#cached_query_flutter---v242)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v2.0.10`
- `cached_query_flutter` - `v2.4.2`

---

#### `cached_query` - `v2.1.2`

- **REFACTOR**: depriciate hasreachedmax on infinite query state. ([3231390e](https://github.com/D-James-GH/cached_query/commit/3231390e5bf2f9d5f53da0ec6914728851754d70))

## 2024-10-22

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.1.1`](#cached_query---v211)
- [`cached_query_flutter` - `v2.4.1`](#cached_query_flutter---v241)
- [`cached_storage` - `v2.0.9`](#cached_storage---v209)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v2.4.1`
- `cached_storage` - `v2.0.9`

---

#### `cached_query` - `v2.1.1`

- **FIX**: typing improvements. ([c45c8f52](https://github.com/D-James-GH/cached_query/commit/c45c8f52741097b3c3ad7f6092df178f946e7154))

## 2024-10-21

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query_flutter` - `v2.4.0`](#cached_query_flutter---v240)

---

#### `cached_query_flutter` - `v2.4.0`

- **FEAT**: added background duration to fetchOnResume ([#52](https://github.com/D-James-GH/cached_query/issues/52)). ([1e71c9b2](https://github.com/D-James-GH/cached_query/commit/1e71c9b28fa9517525389193321002db73db9395))

## 2024-09-14

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.1.0`](#cached_query---v210)
- [`cached_query_flutter` - `v2.3.0`](#cached_query_flutter---v230)
- [`cached_storage` - `v2.0.8`](#cached_storage---v208)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v2.0.8`

---

#### `cached_query` - `v2.1.0`

- **FEAT**: allow multiple caches in flutter. ([4429f6fe](https://github.com/D-James-GH/cached_query/commit/4429f6fef7077eed926f6ed1c2c0112846b2fe96))
- **FEAT**: allow passing a different cache to queries. ([aeb23396](https://github.com/D-James-GH/cached_query/commit/aeb23396b13346df45d47a7cd7b76ef4d7f51a89))

#### `cached_query_flutter` - `v2.3.0`

- **FEAT**: allow multiple caches in flutter. ([4429f6fe](https://github.com/D-James-GH/cached_query/commit/4429f6fef7077eed926f6ed1c2c0112846b2fe96))
- **FEAT**: allow passing a different cache to queries. ([aeb23396](https://github.com/D-James-GH/cached_query/commit/aeb23396b13346df45d47a7cd7b76ef4d7f51a89))

## 2024-09-08

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query_flutter` - `v2.2.0`](#cached_query_flutter---v220)

---

#### `cached_query_flutter` - `v2.2.0`

- **FEAT**: add enabled flag to consumer and listener. ([4c340484](https://github.com/D-James-GH/cached_query/commit/4c34048411565495dd891b0928edd9e2a7de9315))
- **FEAT**: add enable flag to infinite query builder. ([a415d847](https://github.com/D-James-GH/cached_query/commit/a415d847d367af38be653e2754aba6bb491f67dc))
- **FEAT**: add enabled flag to query_builder.dart. ([d8de7b6f](https://github.com/D-James-GH/cached_query/commit/d8de7b6fc1837153c73f0c0a74ffdc0d128aae4b))

## 2024-08-19

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.7`](#cached_query---v207)
- [`cached_storage` - `v2.0.7`](#cached_storage---v207)
- [`cached_query_flutter` - `v2.1.4`](#cached_query_flutter---v214)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v2.0.7`
- `cached_query_flutter` - `v2.1.4`

---

#### `cached_query` - `v2.0.7`

- **FIX**: keep time stamp if updating manually. ([1655444e](https://github.com/D-James-GH/cached_query/commit/1655444e74dd77ba2eabdc6a800688ec118d2868))

## 2024-08-19

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.6`](#cached_query---v206)
- [`cached_query_flutter` - `v2.1.3`](#cached_query_flutter---v213)
- [`cached_storage` - `v2.0.6`](#cached_storage---v206)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v2.1.3`
- `cached_storage` - `v2.0.6`

---

#### `cached_query` - `v2.0.6`

- **FIX**: allow updating state to null. ([c0753854](https://github.com/D-James-GH/cached_query/commit/c0753854244e22f3ea2a32b90f2627a9c8ebef40))

## 2024-07-18

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.5`](#cached_query---v205)
- [`cached_query_flutter` - `v2.1.2`](#cached_query_flutter---v212)
- [`cached_storage` - `v2.0.5`](#cached_storage---v205)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v2.0.5`

---

#### `cached_query` - `v2.0.5`

- **REFACTOR**: infinite_query. ([f7d1708b](https://github.com/D-James-GH/cached_query/commit/f7d1708bbb4dcdd2822a118970fd6c3a38ce4f80))
- **FIX**: upgrade rx dart to 0.28.\*. ([2fbcf5c3](https://github.com/D-James-GH/cached_query/commit/2fbcf5c321928d8b49c6e6985e2bfeec98c3f846))

#### `cached_query_flutter` - `v2.1.2`

- **REFACTOR**: infinite_query. ([f7d1708b](https://github.com/D-James-GH/cached_query/commit/f7d1708bbb4dcdd2822a118970fd6c3a38ce4f80))
- **FIX**: upgrade rx dart to 0.28.\*. ([2fbcf5c3](https://github.com/D-James-GH/cached_query/commit/2fbcf5c321928d8b49c6e6985e2bfeec98c3f846))

## 2024-06-18

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.4`](#cached_query---v204)
- [`cached_query_flutter` - `v2.1.1`](#cached_query_flutter---v211)
- [`cached_storage` - `v2.0.4`](#cached_storage---v204)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v2.1.1`
- `cached_storage` - `v2.0.4`

---

#### `cached_query` - `v2.0.4`

- **FIX**: infinite query getting stuck if it has max and the first page is different. ([ce49d295](https://github.com/D-James-GH/cached_query/commit/ce49d295e197e9d6f540d68fd9931b7f532764ee))

## 2024-06-11

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query_flutter` - `v2.1.0`](#cached_query_flutter---v210)

---

#### `cached_query_flutter` - `v2.1.0`

- **FEAT**: listener and consumer widgets ([#36](https://github.com/D-James-GH/cached_query/issues/36)). ([01595f4a](https://github.com/D-James-GH/cached_query/commit/01595f4a225e708587f78b14b05d33e6d6fdc336))

## 2024-05-22

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.3`](#cached_query---v203)
- [`cached_query_flutter` - `v2.0.3`](#cached_query_flutter---v203)
- [`cached_storage` - `v2.0.3`](#cached_storage---v203)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v2.0.3`
- `cached_storage` - `v2.0.3`

---

#### `cached_query` - `v2.0.3`

- **FIX**: add reset of \_currentFuture with whenComplete handler ([#35](https://github.com/D-James-GH/cached_query/issues/35)). ([bf75ef0b](https://github.com/D-James-GH/cached_query/commit/bf75ef0b459107211ddef0991fd93321fdff0e75))

## 2024-05-20

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.2`](#cached_query---v202)
- [`cached_query_flutter` - `v2.0.2`](#cached_query_flutter---v202)
- [`cached_storage` - `v2.0.2`](#cached_storage---v202)

---

#### `cached_query` - `v2.0.2`

- **FIX**: deps update for flutter 3.22 ([#31](https://github.com/D-James-GH/cached_query/issues/31)). ([1fbc044b](https://github.com/D-James-GH/cached_query/commit/1fbc044b7b925066cd4101dc2eefd14c10e801aa))

#### `cached_query_flutter` - `v2.0.2`

- **FIX**: deps update for flutter 3.22 ([#31](https://github.com/D-James-GH/cached_query/issues/31)). ([1fbc044b](https://github.com/D-James-GH/cached_query/commit/1fbc044b7b925066cd4101dc2eefd14c10e801aa))

#### `cached_storage` - `v2.0.2`

- **FIX**: deps update for flutter 3.22 ([#31](https://github.com/D-James-GH/cached_query/issues/31)). ([1fbc044b](https://github.com/D-James-GH/cached_query/commit/1fbc044b7b925066cd4101dc2eefd14c10e801aa))

## 2024-04-25

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.1`](#cached_query---v201)
- [`cached_query_flutter` - `v2.0.1`](#cached_query_flutter---v201)
- [`cached_storage` - `v2.0.1`](#cached_storage---v201)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v2.0.1`
- `cached_storage` - `v2.0.1`

---

#### `cached_query` - `v2.0.1`

- **FIX**: devtools not building. ([03306c4b](https://github.com/D-James-GH/cached_query/commit/03306c4bb56d7e2cea4367cabb3adb9a39e1dd64))

## 2024-03-11

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query_flutter` - `v2.0.0`](#cached_query_flutter---v200)
- [`cached_query` - `v2.0.0`](#cached_query---v200)
- [`cached_storage` - `v2.0.0`](#cached_storage---v200)

---

#### `cached_query_flutter` - `v2.0.0`

#### `cached_query` - `v2.0.0`

#### `cached_storage` - `v2.0.0`

- n

## 2024-03-11

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query_flutter` - `v2.0.0`](#cached_query_flutter---v200)
- [`cached_query` - `v2.0.0`](#cached_query---v200)
- [`cached_storage` - `v2.0.0`](#cached_storage---v200)

---

#### `cached_query_flutter` - `v2.0.0`

- Release 2.0.0

- **FIX**: lints. ([d3677368](https://github.com/D-James-GH/cached_query/commit/d3677368d916e349e50e35e118b7dce4f8619c42))

#### `cached_query` - `v2.0.0`

- Release 2.0.0

- **FIX**: lints. ([d3677368](https://github.com/D-James-GH/cached_query/commit/d3677368d916e349e50e35e118b7dce4f8619c42))

#### `cached_storage` - `v2.0.0`

- Release 2.0.0

## 2024-03-11

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.1`](#cached_query---v201)
- [`cached_query_flutter` - `v2.0.1`](#cached_query_flutter---v201)
- [`cached_storage` - `v1.0.3`](#cached_storage---v103)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v1.0.3`

---

#### `cached_query` - `v2.0.1`

- **FIX**: lints. ([d3677368](https://github.com/D-James-GH/cached_query/commit/d3677368d916e349e50e35e118b7dce4f8619c42))

#### `cached_query_flutter` - `v2.0.1`

- **FIX**: lints. ([d3677368](https://github.com/D-James-GH/cached_query/commit/d3677368d916e349e50e35e118b7dce4f8619c42))

## 2024-03-11

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v2.0.0`](#cached_query---v200)
- [`cached_query_flutter` - `v2.0.0`](#cached_query_flutter---v200)

Packages with other changes:

- [`cached_storage` - `v1.0.2`](#cached_storage---v102)

Packages graduated to a stable release (see pre-releases prior to the stable version for changelog entries):

- `cached_query` - `v2.0.0`
- `cached_query_flutter` - `v2.0.0`
- `cached_storage` - `v1.0.2`

---

#### `cached_query` - `v2.0.0`

#### `cached_query_flutter` - `v2.0.0`

#### `cached_storage` - `v1.0.2`

## 2024-03-11

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.0-dev.3`](#cached_query---v200-dev3)
- [`cached_query_flutter` - `v2.0.0-dev.3`](#cached_query_flutter---v200-dev3)
- [`cached_storage` - `v1.0.2-dev.3`](#cached_storage---v102-dev3)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v1.0.2-dev.3`

---

#### `cached_query` - `v2.0.0-dev.3`

- **FEAT**: add devtools. ([ef621f1f](https://github.com/D-James-GH/cached_query/commit/ef621f1f8a4830d75c9d0cdd2b6b40e9efa8a7cf))
- **DOCS**: add devtools extension. ([3464c736](https://github.com/D-James-GH/cached_query/commit/3464c736f5c7383ea9eafbaf266937ddbe163078))

#### `cached_query_flutter` - `v2.0.0-dev.3`

- **FEAT**: add devtools. ([ef621f1f](https://github.com/D-James-GH/cached_query/commit/ef621f1f8a4830d75c9d0cdd2b6b40e9efa8a7cf))

## 2023-12-13

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.0-dev.2`](#cached_query---v200-dev2)
- [`cached_query_flutter` - `v2.0.0-dev.2`](#cached_query_flutter---v200-dev2)
- [`cached_storage` - `v1.0.2-dev.2`](#cached_storage---v102-dev2)

---

#### `cached_query` - `v2.0.0-dev.2`

- **FEAT**: add devtools package ([#24](https://github.com/D-James-GH/cached_query/issues/24)). ([43ba85ea](https://github.com/D-James-GH/cached_query/commit/43ba85ea3c65debd006a457dfef6aadf9130ef3b))
- **FEAT**: added shouldRefetch call back to the query config. ([#21](https://github.com/D-James-GH/cached_query/issues/21)). ([3e944b64](https://github.com/D-James-GH/cached_query/commit/3e944b64c387487d7315d224759161763c28ccc3))
- **DOCS**: update for storageSerializer and storageDeserializer. ([0b4c4e5f](https://github.com/D-James-GH/cached_query/commit/0b4c4e5fb4a5e005d8e21e48e2ff748036065b47))

#### `cached_query_flutter` - `v2.0.0-dev.2`

- **FEAT**: add devtools package ([#24](https://github.com/D-James-GH/cached_query/issues/24)). ([43ba85ea](https://github.com/D-James-GH/cached_query/commit/43ba85ea3c65debd006a457dfef6aadf9130ef3b))
- **DOCS**: update for storageSerializer and storageDeserializer. ([0b4c4e5f](https://github.com/D-James-GH/cached_query/commit/0b4c4e5fb4a5e005d8e21e48e2ff748036065b47))

#### `cached_storage` - `v1.0.2-dev.2`

- **DOCS**: update for storageSerializer and storageDeserializer. ([0b4c4e5f](https://github.com/D-James-GH/cached_query/commit/0b4c4e5fb4a5e005d8e21e48e2ff748036065b47))

## 2023-11-23

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v2.0.0-dev.1`](#cached_query---v200-dev1)
- [`cached_query_flutter` - `v2.0.0-dev.1`](#cached_query_flutter---v200-dev1)
- [`cached_storage` - `v1.0.2-dev.1`](#cached_storage---v102-dev1)

---

#### `cached_query` - `v2.0.0-dev.1`

- **FEAT**: added storageSerializer and storageDeserializer to the QueryConfig to allow for more flexible storage ([#20](https://github.com/D-James-GH/cached_query/issues/20)). ([4aca144d](https://github.com/D-James-GH/cached_query/commit/4aca144dd49589309d49969f9f11ce42eeff87ce))
- **DOCS**: add change for breaking change. ([67711026](https://github.com/D-James-GH/cached_query/commit/67711026e648dfec1d0f72c90601ffeddb355070))

#### `cached_query_flutter` - `v2.0.0-dev.1`

- **FEAT**: added storageSerializer and storageDeserializer to the QueryConfig to allow for more flexible storage ([#20](https://github.com/D-James-GH/cached_query/issues/20)). ([4aca144d](https://github.com/D-James-GH/cached_query/commit/4aca144dd49589309d49969f9f11ce42eeff87ce))

#### `cached_storage` - `v1.0.2-dev.1`

- **FEAT**: added storageSerializer and storageDeserializer to the QueryConfig to allow for more flexible storage ([#20](https://github.com/D-James-GH/cached_query/issues/20)). ([4aca144d](https://github.com/D-James-GH/cached_query/commit/4aca144dd49589309d49969f9f11ce42eeff87ce))

## 2023-11-23

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v2.0.0-dev.0`](#cached_query---v200-dev0)
- [`cached_query_flutter` - `v2.0.0-dev.0`](#cached_query_flutter---v200-dev0)

Packages with other changes:

- [`cached_storage` - `v1.0.2-dev.0`](#cached_storage---v102-dev0)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v1.0.2-dev.0`

---

#### `cached_query` - `v2.0.0-dev.0`

- **FEAT**: added query logging observer. ([a95896e7](https://github.com/D-James-GH/cached_query/commit/a95896e78e661ac19abf47794253d287e4d9878e))
- **FEAT**: switch mutation to use behaviour subject. ([3e50021a](https://github.com/D-James-GH/cached_query/commit/3e50021a19a6ed44d5757d973c5efddca34f10ce))
- **BREAKING** **FEAT**: return mutation state from mutate function. ([02e29ed0](https://github.com/D-James-GH/cached_query/commit/02e29ed0f5aa53ec874df5468fabe783c7ccc0f0))

#### `cached_query_flutter` - `v2.0.0-dev.0`

- **FEAT**: added query logging observer. ([a95896e7](https://github.com/D-James-GH/cached_query/commit/a95896e78e661ac19abf47794253d287e4d9878e))
- **BREAKING** **FEAT**: return mutation state from mutate function. ([02e29ed0](https://github.com/D-James-GH/cached_query/commit/02e29ed0f5aa53ec874df5468fabe783c7ccc0f0))

## 2023-10-22

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v1.0.1`](#cached_query---v101)
- [`cached_query_flutter` - `v1.0.1`](#cached_query_flutter---v101)
- [`cached_storage` - `v1.0.1`](#cached_storage---v101)

---

#### `cached_query` - `v1.0.1`

- **FIX**: analysis options, for examples. ([0f28d977](https://github.com/D-James-GH/cached_query/commit/0f28d97775c78f9c6972fbd0bd9aee9d13446e7e))
- **FIX**: package updates. ([0a934e2f](https://github.com/D-James-GH/cached_query/commit/0a934e2f5c99231e9d3644a40dae8d52bca5f814))
- **FIX**: better generic type names. ([1e7fb516](https://github.com/D-James-GH/cached_query/commit/1e7fb5165cbc1fb864b7dc61a41d38ab35cd8fc6))

#### `cached_query_flutter` - `v1.0.1`

- **FIX**: analysis options, for examples. ([0f28d977](https://github.com/D-James-GH/cached_query/commit/0f28d97775c78f9c6972fbd0bd9aee9d13446e7e))
- **FIX**: package updates. ([0a934e2f](https://github.com/D-James-GH/cached_query/commit/0a934e2f5c99231e9d3644a40dae8d52bca5f814))
- **FIX**: better generic type names. ([1e7fb516](https://github.com/D-James-GH/cached_query/commit/1e7fb5165cbc1fb864b7dc61a41d38ab35cd8fc6))

#### `cached_storage` - `v1.0.1`

- **FIX**: package updates. ([0a934e2f](https://github.com/D-James-GH/cached_query/commit/0a934e2f5c99231e9d3644a40dae8d52bca5f814))

## 2023-07-08

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v1.0.0`](#cached_query---v100)
- [`cached_query_flutter` - `v1.0.0`](#cached_query_flutter---v100)
- [`cached_storage` - `v1.0.0`](#cached_storage---v100)

Packages with other changes:

- There are no other changes in this release.

Packages graduated to a stable release (see pre-releases prior to the stable version for changelog entries):

- `cached_query` - `v1.0.0`
- `cached_query_flutter` - `v1.0.0`
- `cached_storage` - `v1.0.0`

---

#### `cached_query` - `v1.0.0`

#### `cached_query_flutter` - `v1.0.0`

#### `cached_storage` - `v1.0.0`

## 2023-07-08

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query_flutter` - `v1.0.0-dev.2`](#cached_query_flutter---v100-dev2)

---

#### `cached_query_flutter` - `v1.0.0-dev.2`

- **FEAT**: Added `buildWhen` to other query builders ([#15](https://github.com/D-James-GH/cached_query/issues/15)). ([a8f58359](https://github.com/D-James-GH/cached_query/commit/a8f583598b19a1fc11970f557dfdc3201f060b02))
- **FEAT**: added `buildWhen` parameter in `QueryBuilder` for conditional rebuilding ([#14](https://github.com/D-James-GH/cached_query/issues/14)). ([4d2d3678](https://github.com/D-James-GH/cached_query/commit/4d2d36780c8050912793cc9bfe86534fb2f023da))

## 2023-06-19

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query_flutter` - `v1.0.0-dev.1`](#cached_query_flutter---v100-dev1)

---

#### `cached_query_flutter` - `v1.0.0-dev.1`

- chore: update packages

## 2023-06-19

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v1.0.0-dev.1`](#cached_query---v100-dev1)
- [`cached_query_flutter` - `v0.6.0+3`](#cached_query_flutter---v0603)
- [`cached_storage` - `v1.0.0-dev.2`](#cached_storage---v100-dev2)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v0.6.0+3`
- `cached_storage` - `v1.0.0-dev.2`

---

#### `cached_query` - `v1.0.0-dev.1`

## 2023-06-19

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_storage` - `v1.0.0-dev.1`](#cached_storage---v100-dev1)

---

#### `cached_storage` - `v1.0.0-dev.1`

## 2023-03-04

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v0.6.0`](#cached_query---v060)

Packages with other changes:

- [`cached_storage` - `v0.2.0+4`](#cached_storage---v0204)
- [`cached_query_flutter` - `v0.6.0+2`](#cached_query_flutter---v0602)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v0.2.0+4`
- `cached_query_flutter` - `v0.6.0+2`

---

#### `cached_query` - `v0.6.0`

- **BREAKING** **FEAT**: add filterFn to CachedQuery.instance.refetchQueries(). ([1d452bba](https://github.com/D-James-GH/cached_query/commit/1d452bba691a112be92b5658fbf6c30b628e78d2))

## 2023-02-18

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v0.5.0+1`](#cached_query---v0501)
- [`cached_query_flutter` - `v0.6.0+1`](#cached_query_flutter---v0601)
- [`cached_storage` - `v0.2.0+3`](#cached_storage---v0203)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_query_flutter` - `v0.6.0+1`
- `cached_storage` - `v0.2.0+3`

---

#### `cached_query` - `v0.5.0+1`

- **DOCS**: update docs for the depreciation of updateInfiniteQuery. ([9fa99ef6](https://github.com/D-James-GH/cached_query/commit/9fa99ef62735e512d5b24c4beb05fa7f23481c4d))

## 2023-02-18

### Changes

---

Packages with breaking changes:

- [`cached_query` - `v0.5.0`](#cached_query---v050)
- [`cached_query_flutter` - `v0.6.0`](#cached_query_flutter---v060)

Packages with other changes:

- [`cached_storage` - `v0.2.0+2`](#cached_storage---v0202)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v0.2.0+2`

---

#### `cached_query` - `v0.5.0`

- **BREAKING** **FEAT**: combine updateInfiniteQuery and updateQuery in the global CachedQuery object. ([e8fd8602](https://github.com/D-James-GH/cached_query/commit/e8fd86029af9cebc9f06f0d20e432865a02db69e))

#### `cached_query_flutter` - `v0.6.0`

- **BREAKING** **FEAT**: combine updateInfiniteQuery and updateQuery in the global CachedQuery object. ([e8fd8602](https://github.com/D-James-GH/cached_query/commit/e8fd86029af9cebc9f06f0d20e432865a02db69e))

## 2023-01-25

### Changes

---

Packages with breaking changes:

- There are no breaking changes in this release.

Packages with other changes:

- [`cached_query` - `v0.4.0+1`](#cached_query---v0401)
- [`cached_query_flutter` - `v0.5.0+1`](#cached_query_flutter---v0501)
- [`cached_storage` - `v0.2.0+1`](#cached_storage---v0201)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

- `cached_storage` - `v0.2.0+1`

---

#### `cached_query` - `v0.4.0+1`

- **DOCS**: update to query config flutter. ([2b729f49](https://github.com/D-James-GH/cached_query/commit/2b729f49a13864abb3d4f2bffadb0fdce2297fb0))

#### `cached_query_flutter` - `v0.5.0+1`

- **DOCS**: update to query config flutter. ([2b729f49](https://github.com/D-James-GH/cached_query/commit/2b729f49a13864abb3d4f2bffadb0fdce2297fb0))
