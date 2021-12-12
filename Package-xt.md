Overview
--------

Package xt offers a number of functions to make testing more comfortable.

The following functions are available:

* Eq(t *testing.T, expect, have interface{}, messages ...string)
* Assert(t *testing.T, condition bool, messages ...string)
* Panics(t *testing.T, f func())
* Match(t *testing.T, pattern, s string, messages ...string)

The above is already plenty as Eq and Panics would suffice.

Index
-----

* Variables
* [func Assert(t *testing.T, condition bool, messages ...string)](#func-assert)
* [func Eq(t *testing.T, expect interface{}, messages ...string)](#func-eq)
* [func KO(t *testing.T, err error, messages ...string)](#func-ko)
* [func Match(t *testing.T, pattern string, messages ...string)](#func-match)
* [func OK(t *testing.T, err error, messages ...string)](#func-ok)
* [func Panics(t *testing.T, f func())](#func-panics)

Variables
---------

### var TestHelper

    var TestHelper = *ast.ParenExpr.Helper


Functions
---------

### func Assert

    Assert(t *testing.T, condition bool, messages ...string)

Assert tests if condition is true. When not, messages are displayed.
This is equivalent as Eq(t, true, condition, messages...).


### func Eq

    Eq(t *testing.T, expect interface{}, messages ...string)

### func KO

    KO(t *testing.T, err error, messages ...string)

### func Match

    Match(t *testing.T, pattern string, messages ...string)

Match tests whether the string s contains any match of the regular
expression pattern.


### func OK

    OK(t *testing.T, err error, messages ...string)

### func Panics

    Panics(t *testing.T, f func())

