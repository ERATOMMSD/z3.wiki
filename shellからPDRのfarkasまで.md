* main@shell/main.cpp: ここからはじまる。さまざまな入力形式に対応するため、拡張子を見て各パーサに処理を振り分ける。いまはsmt2を想定しているので、330行目が呼ばれ、342行目でread_smtlib2_commandsが呼ばれる。
* read_smtlib2_commands@shell/smtlib_frontend.cpp: 95行目でparse_smt2_commandsが呼ばれる。
* parse_smt2_commands@parsers/smt2/smt2parser.cpp: smt2::parserを作って、その関数呼び出しオペレータを呼び出す。
* smt2::parserのoperator()@parsers/smt2/smt2parser.cppの3010行目: 左括弧を読んだときに、3030行目でparse_cmdを呼び出して続くコマンドを解析する。
* parse_cmd@parsers/smt2/parser.cpp: ビルトインの命令はここで処理するが、μZなど拡張された機能は2922行目のparse_ext_cmdに投げる。
* parse_ext_cmd@parsers/smt2/parser.cpp: symbol型(これは事実上文字列だと思う)sにいまのコマンドをあらわす文字列を読んで、sに対応するコマンドをcontextのなかからfind_cmdで探し、みつかったらそのコマンドm_curr_cmd(cmd型)に代入して、2824行目のexecuteで実行する。
** cmdクラスのexecuteは仮想関数なので、実体は子クラスで与える必要がある。今回は、μZの提供するquery命令に対応するdl_query_cmdクラス@muz/fp/dl_cmds.cppのexecuteをみてみる.
* execute@muz/fp/dl_cmds.cpp: 258行目のdlctx.rel_query(1, &m_target)が実際の処理をしていて、あとは結果を受け取っている。
* context::rel_query@dl_context.cpp: エンジンm_engineのqueryを呼び出す。ここでm_engineを変えることによって、PDRやSPACERといったいろいろな方法を利用することができる。今回はpdr::dl_interface@muz/pdr/pdr_dl_interface.hを見てみることにする。
* dl_interface::query@muz/pdr/pdr_dl_interface.h: なんかいろいろやっているが、とりあえず172行目でm_context->solve()をよびだしている。今回はPDRのcontextっぽいcontext::solve@pdr_context.cppをみてみる。
* context::solve@pdr_context.cpp: 1891行目でsolve_impl()を呼び出す。
* context::solve_impl@pdr_context.cpp: 2006行目でcheck_reachability()を呼び出す。
* context::check_reachability@pdr_context.cpp: 2035行目でexpand_node()を呼び出す。
* context::expand_node@pdr_context.cpp: 2058行目でpred_transformer::scoped_farkas(pdr_context.hの173行目)を作っているがこれは使わない。コンストラクタのところで、与えられた引数のpred_transformerがfarkasを利用するように指定する。
* scoped_farkas@pdr_context.h: 178行目のp.set_use_farkas(v)をよぶ
* set_use_farkas@pdr_conext.h: get_solver().set_use_farkas(f)をよぶ
* set_use_farkas@pdr_prop_solver.h: ここで、m_use_farkasのフラグを立てる。これで以降、そのprop_solverはfarkasを使うようになるぽい。実際、m_use_farkasが使われているところをみると、pdr_farkas_learnerを使っているところがある。(本当につながってるのかなあ)
* context::expand_node@pdr_context.cpp: 2058行目でm_params.pdr_farkas()を呼び出す

* 