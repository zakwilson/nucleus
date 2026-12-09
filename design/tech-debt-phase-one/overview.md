# Tech debt cleanup

LLM prototyping has resulted in a prototype-quality compiler. That's getting upgraded to pre-release the old-fashioned way in this stage.

## Add abstractions

These were spelled out several times in the codebase

* node/index-of
* keyword/keyword
* keyword/keyword-name

## Remove legacy warnings

The robot added warnings for legacy spellings. Without legacy codebases, they're just cruft.

* legacy-marker-tail
* legacy-marker-name
* legacy-marker-ref
* reject-legacy-marker
* rd-at-legacy-marker

todo:

* retired-form-message

## Functions to refactor later

* name-edit-distance
* private-name-message
* dyn-sig-safety
* struct-field-idx
* qq-binder-slot
* builtin-type-name
* tool-lib-graph - concat-av
* depfile-escape-into


(defn depfile-escape-into-new (out:&String p:StrView):void
  (let (ci (chars p))
    (doseq-iter (c ci)
      (case c
            (char "\\") (str-into out "\\ ")
            (char "#")  (str-into out "\\#")
            (char "$")  (str-into out "$$")
            (string-push-char out c)))))

## Types to change

all compiler-types that are just `ptr`


## Move to a dedicated file

* Edit distance and suggest-better

## Protocols to implement

StrView Seq

## Retype functions

* generic-has-receiver-method
* resolve-map-closure
* fn-make-invoke-method
* boxedfn-canonical
* split-colon-segments
* abstract-call-via-protocol
* abstract-call-via-generic
* prescan-shape-extends
* prescan-extends
* template-app-display

## Eliminate arrays

Use vectors most places

## generic-find should not take maybe

Most of the generic-find-* functions take ?&Generic; callers should ensure there's a &Generic

## StrView as Coll/Seq

## Investigate

* constraints-at
* creq-picked-spec return value

## Add features

* doseq-multi for parallel sequences
* get-in, field-in
* with-match

## use nucleus.allocator
