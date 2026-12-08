# Test



"data:image/svg+xml;utf8," & EncodeUrl("<svg xmlns='http://ww
                                         w.w3.org/2000/svg' width='" & Text(Self.Width; "0") & "' height='" & Text(Self.Height; "0") & "'><text transform='translate(" & Text(Self.Width / 2 + 4; "0") & "," & Text(Self.Heig
                                                                                                                                           ht - 6; "0") & ") rotate(-90)' font-family='Segoe UI,Arial' font-size='13' font-weight='600' fill='#333333'>" & Substitute(ThisItem.Nom; "&"; "&amp;") & "</text></svg>")
 
