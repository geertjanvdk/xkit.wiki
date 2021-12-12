xt
==

Overview
--------

Package xt offers a number of functions to make testing more comfortable.

The following functions are available:

* Eq(t *testing.T, expect, have interface{}, messages ...string)
* Assert(t *testing.T, condition bool, messages ...string)
* Panics(t *testing.T, f func())
* Match(t *testing.T, pattern, s string, messages ...string)

The above is already plenty as Eq and Panics would suffice.

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

Index
-----

* Variables
* [func Assert(t *testing.T, condition bool, messages ...string)](#func-000)
* [func Eq(t *testing.T, expect interface{}, messages ...string)](#func-001)
* [func KO(t *testing.T, err error, messages ...string)](#func-002)
* [func Match(t *testing.T, pattern string, messages ...string)](#func-003)
* [func OK(t *testing.T, err error, messages ...string)](#func-004)
* [func Panics(t *testing.T, f func())](#func-005)

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

Variables
---------

### var TestHelper

    var TestHelper = *ast.ParenExpr.Helper



- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

Functions
---------

### func Assert <a name="func-000"></a>

    Assert(t *testing.T, condition bool, messages ...string)

Assert tests if condition is true. When not, messages are displayed.
This is equivalent as Eq(t, true, condition, messages...).


### func Eq <a name="func-001"></a>

    Eq(t *testing.T, expect interface{}, messages ...string)

### func KO <a name="func-002"></a>

    KO(t *testing.T, err error, messages ...string)

### func Match <a name="func-003"></a>

    Match(t *testing.T, pattern string, messages ...string)

Match tests whether the string s contains any match of the regular
expression pattern.


### func OK <a name="func-004"></a>

    OK(t *testing.T, err error, messages ...string)

### func Panics <a name="func-005"></a>

    Panics(t *testing.T, f func())

