Code compiles with `tsc`, but crashes `tsgo`.

```
node --run build
```

```
panic: Diagnostic emitted without context

goroutine 152 [running]:
github.com/microsoft/typescript-go/internal/transformers/declarations.throwDiagnostic({0x2, {0x0, 0x0, 0x0}, {0xc00000a090, 0xa}, 0xc0000e0008, {0xc0000203c0, 0x32}})
        github.com/microsoft/typescript-go/internal/transformers/declarations/transform.go:226 +0x4d
github.com/microsoft/typescript-go/internal/transformers/declarations.(*SymbolTrackerImpl).handleSymbolAccessibilityError(0xc00030a500, {0x2, {0x0, 0x0, 0x0}, {0xc00000a090, 0xa}, 0xc0000e0008, {0xc0000203c0, 0x32}})
        github.com/microsoft/typescript-go/internal/transformers/declarations/tracker.go:179 +0xc3
github.com/microsoft/typescript-go/internal/transformers/declarations.(*SymbolTrackerImpl).TrackSymbol(0xc00030a500, 0x7ff6cf301034?, 0xc00112b378?, 0xcf1c936f?)
        github.com/microsoft/typescript-go/internal/transformers/declarations/tracker.go:162 +0xc5
github.com/microsoft/typescript-go/internal/checker.(*SymbolTrackerImpl).TrackSymbol(0xc00160fa10, 0xc000fbee78, 0xc0000e0008, 0xc09e8)
        github.com/microsoft/typescript-go/internal/checker/symboltracker.go:39 +0x42
github.com/microsoft/typescript-go/internal/checker.(*NodeBuilderImpl).lookupSymbolChain(0xc00018c070, 0xc000fbee78, 0xc09e8, 0x1)
        github.com/microsoft/typescript-go/internal/checker/nodebuilderimpl.go:953 +0x3b
github.com/microsoft/typescript-go/internal/checker.(*NodeBuilderImpl).symbolToTypeNode(0xc00018c070, 0xc00112c000?, 0xc09e8, 0x0)
        github.com/microsoft/typescript-go/internal/checker/nodebuilderimpl.go:516 +0x48
github.com/microsoft/typescript-go/internal/checker.(*NodeBuilderImpl).typeToTypeNode(0xc00018c070, 0xc00112c000?)
        github.com/microsoft/typescript-go/internal/checker/nodebuilderimpl.go:3030 +0x1a0c
github.com/microsoft/typescript-go/internal/checker.(*NodeBuilderImpl).serializeTypeForDeclaration(0xc00018c070, 0xc0000b22a0, 0x800081c0d?, 0x7ff6cfb3c2c0?)
        github.com/microsoft/typescript-go/internal/checker/nodebuilderimpl.go:2022 +0x265
github.com/microsoft/typescript-go/internal/checker.(*NodeBuilder).SerializeTypeForDeclaration(0xc00160f950, 0xc0000b22a0, 0xc000686e00, 0x20a00000002?, 0x580a38?, 0x0?, {0x7ff6cfb3c2c0?, 0xc00030a500?})
        github.com/microsoft/typescript-go/internal/checker/nodebuilder.go:108 +0x54
github.com/microsoft/typescript-go/internal/checker.(*EmitResolver).CreateTypeOfDeclaration(0xc000169680, 0xc0000b0e60, 0xc0000b22a0, 0xc0000e0008, 0x81c0d, 0x8, {0x7ff6cfb3c2c0, 0xc00030a500})
        github.com/microsoft/typescript-go/internal/checker/emitresolver.go:942 +0x174
github.com/microsoft/typescript-go/internal/transformers/declarations.(*DeclarationTransformer).ensureType(0xc0017100e0, 0xc0000b22a0, 0x17?)
        github.com/microsoft/typescript-go/internal/transformers/declarations/transform.go:1174 +0x28d
github.com/microsoft/typescript-go/internal/transformers/declarations.(*DeclarationTransformer).visitDeclarationStatements(0xc0017100e0, 0xc0000b22a0)
        github.com/microsoft/typescript-go/internal/transformers/declarations/transform.go:1033 +0x87a
github.com/microsoft/typescript-go/internal/transformers/declarations.(*DeclarationTransformer).visit(0x7ff6cf026ad1?, 0x0?)
        github.com/microsoft/typescript-go/internal/transformers/declarations/transform.go:195 +0xfc
github.com/microsoft/typescript-go/internal/ast.(*NodeVisitor).VisitSlice(0xc0002c02a0, {0xc0000ac380, 0x3, 0x3})
        github.com/microsoft/typescript-go/internal/ast/visitor.go:148 +0xc2
github.com/microsoft/typescript-go/internal/ast.(*NodeVisitor).VisitNodes(0xc0002c02a0, 0xc0000d6260)
        github.com/microsoft/typescript-go/internal/ast/visitor.go:99 +0x37
github.com/microsoft/typescript-go/internal/transformers/declarations.(*DeclarationTransformer).transformSourceFile(0xc0017100e0, 0xc0000e0008)
        github.com/microsoft/typescript-go/internal/transformers/declarations/transform.go:263 +0x3a
github.com/microsoft/typescript-go/internal/transformers/declarations.(*DeclarationTransformer).visitSourceFile(0xc0017100e0, 0xc0000e0008)
        github.com/microsoft/typescript-go/internal/transformers/declarations/transform.go:250 +0x1a7
github.com/microsoft/typescript-go/internal/transformers/declarations.(*DeclarationTransformer).visit(0x7ff6cee436df?, 0x7ff6cf73b660?)
        github.com/microsoft/typescript-go/internal/transformers/declarations/transform.go:178 +0xe5
github.com/microsoft/typescript-go/internal/ast.(*NodeVisitor).VisitNode(0x20a71bcf248?, 0xc001720348?)
        github.com/microsoft/typescript-go/internal/ast/visitor.go:51 +0x27
github.com/microsoft/typescript-go/internal/ast.(*NodeVisitor).VisitSourceFile(...)
        github.com/microsoft/typescript-go/internal/ast/visitor.go:36
github.com/microsoft/typescript-go/internal/transformers.(*Transformer).TransformSourceFile(...)
        github.com/microsoft/typescript-go/internal/transformers/transformer.go:40
github.com/microsoft/typescript-go/internal/compiler.getDeclarationDiagnostics({0x7ff6cfb4b1c0, 0xc001720348}, 0xc0000e0008)
        github.com/microsoft/typescript-go/internal/compiler/emitter.go:492 +0x105
github.com/microsoft/typescript-go/internal/compiler.(*Program).getDeclarationDiagnosticsForFile(0xc00016cfc8, {0x7ff6cfb34a98, 0x7ff6d02527a0}, 0xc0000e0008)
        github.com/microsoft/typescript-go/internal/compiler/program.go:1188 +0xda
github.com/microsoft/typescript-go/internal/compiler.(*Program).collectDiagnostics(0xc0001cae0c?, {0x7ff6cfb34a98?, 0x7ff6d02527a0?}, 0xc000f9fef0?, 0xe0?, 0xc000f9ff48?)
        github.com/microsoft/typescript-go/internal/compiler/program.go:442 +0x70
github.com/microsoft/typescript-go/internal/compiler.(*Program).GetDeclarationDiagnostics(...)
        github.com/microsoft/typescript-go/internal/compiler/program.go:1069
github.com/microsoft/typescript-go/internal/execute/incremental.(*emitFilesHandler).emitFilesIncremental.func1.1()
        github.com/microsoft/typescript-go/internal/execute/incremental/emitfileshandler.go:132 +0x10b
github.com/microsoft/typescript-go/internal/core.(*parallelWorkGroup).Queue.func1()
        github.com/microsoft/typescript-go/internal/core/workgroup.go:40 +0x13
sync.(*WaitGroup).Go.func1()
        sync/waitgroup.go:239 +0x4a
created by sync.(*WaitGroup).Go in goroutine 22
        sync/waitgroup.go:237 +0x73
```