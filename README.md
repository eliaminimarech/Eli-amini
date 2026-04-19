# Eli-amini
const bible = require("../data/bible.json");  async function searchBible(query) {   let results = bible.filter(v =>     v.text.toLowerCase().includes(query.toLowerCase())   );    return results.slice(0, 3).map(v =>     `${v.book} ${v.chapter}:${v.verse} - ${v.text}`   ).join("\n"); }  module.exports = { searchBible };
